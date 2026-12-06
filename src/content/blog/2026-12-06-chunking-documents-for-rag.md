---
title: "Chunking documents for RAG: size, overlap, and splitting on structure"
description: "How you split documents decides what your retriever can find. A practical guide to chunk size, overlap, heading-aware splitting, and checking the result."
date: 2026-12-06
tags: [ai-engineering, rag, llm, python]
lang: en
---

## Retrieval can only return what you indexed

In a retrieval-augmented generation (RAG) pipeline, the model never sees your documents directly. It sees the handful of chunks the retriever returns. If an answer is split across two chunks, or buried in a chunk full of unrelated text, the retriever may miss it and the model will answer from whatever it did get. Before tuning prompts or swapping embedding models, it is worth looking at how the documents were cut up in the first place.

This post covers the decisions that matter most: chunk size, overlap, splitting along the document's own structure, and keeping enough metadata to make each chunk understandable on its own.

## Chunk size is a trade-off

An embedding turns a whole chunk into one vector. That has two consequences:

- **Large chunks** carry more context, but the vector becomes an average of several topics. A query about one paragraph has to compete with everything else in the chunk, and you spend more of the model's context window on text it does not need.
- **Small chunks** match queries precisely, but a single sentence often lacks the context needed to answer ("It must be renewed every two years" - what must?).

There is no universal right number. A common starting point is a few hundred tokens per chunk, then adjusting based on measurements on your own questions. Also check the embedding model's maximum input length: many models silently truncate longer inputs, so anything past the limit simply never gets embedded.

Measure size in tokens, not characters, because that is what both the embedding model and the LLM count. With `tiktoken`:

```python
import tiktoken

enc = tiktoken.get_encoding("cl100k_base")

def n_tokens(text: str) -> int:
    return len(enc.encode(text))
```

Use the tokenizer that matches your embedding model if it is not an OpenAI one; the counts differ between tokenizers, but the order of magnitude is usually close enough for sizing chunks.

## Overlap keeps boundary sentences findable

When you cut text at fixed intervals, some facts land right on the boundary. Overlap repeats the end of one chunk at the start of the next so that such a sentence appears whole in at least one chunk. A small overlap, for example 10-20% of the chunk size, is a reasonable default.

Overlap is not free: it increases the number of chunks, the storage, and the chance that the retriever returns near-duplicates. If you see the same passage twice in your top results, reduce overlap or de-duplicate results before building the prompt.

## Split on structure first, size second

Most real documents already tell you where the topics change: headings in Markdown or HTML, sections in a PDF, articles in a legal text, functions in source code. Splitting on those boundaries first, and only falling back to size limits inside long sections, produces chunks that each cover one thing.

Here is a small, dependency-free splitter for Markdown that does exactly that:

```python
import re

def split_markdown(text: str, max_tokens: int = 400, overlap: int = 50):
    chunks = []
    heading_path: list[str] = []
    buffer: list[str] = []

    def flush():
        body = "\n".join(buffer).strip()
        buffer.clear()
        if not body:
            return
        tokens = enc.encode(body)
        start = 0
        while start < len(tokens):
            piece = enc.decode(tokens[start:start + max_tokens])
            chunks.append({"headings": " > ".join(heading_path), "text": piece})
            if start + max_tokens >= len(tokens):
                break
            start += max_tokens - overlap

    for line in text.splitlines():
        m = re.match(r"^(#{1,6})\s+(.*)", line)
        if m:
            flush()
            level = len(m.group(1))
            heading_path[:] = heading_path[: level - 1] + [m.group(2).strip()]
        else:
            buffer.append(line)
    flush()
    return chunks
```

Short sections become one chunk each. Long sections are cut by token count with overlap. Cutting raw tokens can split a word or sentence in the middle; if that matters for your content, split the section into sentences or paragraphs first and pack them into chunks up to the limit. Libraries such as LangChain's text splitters offer ready-made recursive and Markdown-header splitters if you prefer not to maintain your own.

## Make every chunk stand on its own

A chunk that says "The deadline is 30 days" is useless without knowing which document and section it came from. Keep that context with the chunk:

```python
for c in chunks:
    c["embed_text"] = f"{doc_title}\n{c['headings']}\n\n{c['text']}"
    c["source"] = doc_path
```

Embedding the title and heading path together with the body often helps queries that mention the topic name, which the paragraph itself may never repeat. Storing the source path lets you show citations and filter by document later.

## Check the result before tuning anything else

Chunking bugs are easy to spot once you look:

1. Print the token-count distribution. Thousands of 5-token chunks usually mean headings or table rows ended up alone.
2. Read a random sample of chunks. Each one should make sense to a person without the surrounding page.
3. Run a set of real questions with known answers and check whether the right chunk appears in the top results. Recall@k and MRR are simple metrics for this, and they let you compare chunk sizes with numbers instead of impressions.

Change one parameter at a time, re-index, and re-run the same questions. Chunking is cheap to iterate on compared to fine-tuning, and it is often where the biggest retrieval improvements are hiding.
