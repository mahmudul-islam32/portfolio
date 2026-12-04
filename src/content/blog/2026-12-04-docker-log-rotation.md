---
title: "Stop Docker container logs from filling your disk"
description: "Docker's default json-file driver never rotates logs. Here is how to find oversized logs, set size limits in daemon.json or Compose, and apply them safely."
date: 2026-12-04
tags: [docker, linux, it-administration, operations]
lang: en
---

## The slow leak

A server that has been running fine for months suddenly reports `No space left on device`. Postgres refuses writes, deployments fail, and `df -h` shows the root filesystem at 100%. Very often the culprit is not a database or an upload folder but a single chatty container whose log file has grown to tens of gigabytes.

The reason is simple: Docker's default logging driver is `json-file`, and by default it does **not** rotate anything. Every line a container writes to stdout or stderr is appended to a file on the host, forever, until the container is removed.

## Finding the offenders

Check which driver the daemon uses:

```bash
docker info --format '{{.LoggingDriver}}'
```

If it prints `json-file`, the logs live under `/var/lib/docker/containers/<id>/<id>-json.log`. List the biggest ones:

```bash
sudo du -h /var/lib/docker/containers/*/*-json.log | sort -h | tail -n 5
```

To map a container ID back to a name:

```bash
docker ps -a --no-trunc --format '{{.ID}}  {{.Names}}' | grep <id-prefix>
```

And to see the logging config a specific container was created with:

```bash
docker inspect --format '{{json .HostConfig.LogConfig}}' my-container
```

A result like `{"Type":"json-file","Config":{}}` means no limits at all.

## Emergency relief: truncate, don't delete

If the disk is full right now, you need space before you fix the configuration. Do not `rm` the log file: the Docker daemon still holds it open, so the space is not released until the container stops, and `docker logs` may get confused. Truncate it instead:

```bash
sudo truncate -s 0 /var/lib/docker/containers/<id>/<id>-json.log
```

You lose that container's history, so copy out anything you need first. This is a band-aid; the file will grow again.

## The real fix: limits in daemon.json

Set a default for every new container in `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3",
    "compress": "true"
  }
}
```

With this, each container keeps at most three files of 10 MB, and rotated files are compressed. Note that the values in `log-opts` must be strings, including the numbers; `"max-file": 3` without quotes makes the daemon refuse to start.

Validate the file before restarting, because a broken `daemon.json` takes every container down with it:

```bash
sudo dockerd --validate --config-file /etc/docker/daemon.json
sudo systemctl restart docker
```

(`--validate` exists in recent Docker releases; on older ones, at least run the file through `jq . /etc/docker/daemon.json` to catch syntax errors.)

### The catch: existing containers keep their old settings

This is the part people miss. Log options are fixed when a container is **created**. Restarting the daemon or the container does not apply the new defaults to containers that already exist. You have to recreate them:

```bash
docker compose up -d --force-recreate
```

or, for a plain `docker run` container, remove it and run it again. Afterwards, `docker inspect` should show the new `max-size` and `max-file` values.

## Alternative: the `local` driver

Docker also ships a `local` logging driver that rotates and compresses by default and uses a more compact on-disk format:

```json
{
  "log-driver": "local"
}
```

It still works with `docker logs`. The trade-off is that the files are not plain JSON, so tools that tail `*-json.log` directly (some log shippers are configured this way) will not read them. If you ship logs by reading those files, stay with `json-file` plus limits; if you only use `docker logs` or a driver-based shipper, `local` is a sensible default.

## Per-service limits in Compose

Sometimes one service is much noisier than the rest, or you do not control the host's `daemon.json`. Compose lets you set logging per service:

```yaml
services:
  api:
    image: my-api:latest
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "5"
```

A YAML anchor keeps this from being repeated for every service:

```yaml
x-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"

services:
  api:
    image: my-api:latest
    logging: *default-logging
  worker:
    image: my-worker:latest
    logging: *default-logging
```

The same options work with `docker run`:

```bash
docker run -d --log-opt max-size=10m --log-opt max-file=3 nginx
```

## Choosing the numbers

Rotation means old lines are thrown away, so the limit is really a question of how far back you need to look with `docker logs`. If logs are shipped to a central system (Loki, Elasticsearch, a cloud logging service), the local copy only needs to cover a short gap, and a few tens of megabytes per container is plenty. If the host is the only place logs exist, either raise the limits deliberately or, better, start shipping them somewhere else.

It also helps to multiply it out: with `max-size: 10m` and `max-file: 3`, twenty containers use at most about 600 MB for logs. That is a number you can plan disk space around, unlike "unlimited".

## A quick checklist

- `docker info` shows which driver is the default.
- `du` on `/var/lib/docker/containers` finds the large logs.
- Truncate, never `rm`, a log file that is still open.
- Set `max-size` and `max-file` (as strings) in `daemon.json`, or use the `local` driver.
- Recreate containers so the new settings actually apply.
- Check with `docker inspect` that they did.

Ten minutes of setup here prevents one of the most avoidable outages a small Docker host can have.
