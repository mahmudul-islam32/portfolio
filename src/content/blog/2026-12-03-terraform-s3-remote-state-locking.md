---
title: "Terraform remote state on S3 with native locking"
description: "Moving Terraform state from a laptop to a versioned, private S3 bucket with use_lockfile locking, minimal IAM permissions, and a safe migration path."
date: 2026-12-03
tags: [cloud, aws, terraform, devops]
lang: en
---

## Local state stops working the day a second person shows up

Terraform keeps a state file that maps your configuration to real resources. By default it is `terraform.tfstate` in the working directory. That is fine while you experiment alone. It falls apart once a colleague, a CI pipeline, or your second laptop also runs `terraform apply`: everyone has their own copy, nobody knows which one is current, and two applies at the same time can corrupt it.

The usual fix on AWS is an S3 backend. Since Terraform 1.10 the S3 backend can lock state with a lock file in the same bucket, so you no longer need a separate DynamoDB table just for locking. This is the setup I use.

## Create the bucket once, by hand

The state bucket is the one piece I do not manage with the same Terraform configuration that uses it. Chicken and egg. I create it with the AWS CLI and never touch it again:

```bash
BUCKET=acme-tfstate-123456789012
REGION=eu-central-1

aws s3api create-bucket \
  --bucket "$BUCKET" --region "$REGION" \
  --create-bucket-configuration LocationConstraint="$REGION"

aws s3api put-bucket-versioning \
  --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled

aws s3api put-public-access-block \
  --bucket "$BUCKET" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Versioning is the important one. State files contain resource IDs and often secrets such as database passwords, and a bad apply can leave state in a shape you regret. With versioning on, every write keeps the previous version, so you can always go back. New S3 buckets are encrypted at rest with S3-managed keys by default; if your organisation requires a customer-managed KMS key, add that with `put-bucket-encryption`.

## Point Terraform at it

```hcl
terraform {
  required_version = ">= 1.10"

  backend "s3" {
    bucket       = "acme-tfstate-123456789012"
    key          = "prod/network/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

A few things worth knowing:

- **`key` is your layout.** I use `<environment>/<component>/terraform.tfstate`. One bucket can hold state for many stacks, and small, separate states keep plans fast and limit the blast radius of a mistake.
- **`use_lockfile = true`** makes Terraform write `prod/network/terraform.tfstate.tflock` next to the state while an operation runs. A second `apply` sees the lock and waits or fails instead of racing.
- **No variables here.** Backend blocks are evaluated before variables exist. If you need different buckets per environment, leave the values out and pass them at init time with `terraform init -backend-config=backend-prod.hcl`.

## Migrate existing local state

If you already have a local `terraform.tfstate`, add the backend block and run:

```bash
terraform init -migrate-state
```

Terraform asks whether to copy the existing state to the new backend. Say yes, then confirm nothing changed:

```bash
terraform plan
```

The plan should show no changes. If it does, stop and find out why before applying anything. Once you are happy, delete the local `terraform.tfstate` and `terraform.tfstate.backup` files and make sure `*.tfstate*` is in `.gitignore`. State does not belong in Git.

## Give it only the permissions it needs

The role or user that runs Terraform needs a small set of S3 permissions for the backend, on top of whatever it needs to manage your actual resources:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::acme-tfstate-123456789012",
      "Condition": { "StringLike": { "s3:prefix": "prod/network/*" } }
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::acme-tfstate-123456789012/prod/network/terraform.tfstate"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::acme-tfstate-123456789012/prod/network/terraform.tfstate.tflock"
    }
  ]
}
```

Scoping by key means a CI job for one stack cannot read or overwrite the state of another. That matters more than it sounds, because read access to state is often read access to secrets.

## When things go wrong

**A stale lock.** If a run is killed halfway, for example a cancelled CI job, the lock file can stay behind. Terraform prints the lock ID in its error. Make sure nothing is actually running, then:

```bash
terraform force-unlock <LOCK_ID>
```

**Broken state.** List the versions and pick the last good one:

```bash
aws s3api list-object-versions \
  --bucket acme-tfstate-123456789012 \
  --prefix prod/network/terraform.tfstate
```

Download a specific version with `aws s3api get-object --version-id ...`, inspect it, and push it back with `terraform state push` only when you are sure it is the one you want.

## Coming from DynamoDB locking

If your existing backends use `dynamodb_table`, that option still works but is deprecated. You can set both `dynamodb_table` and `use_lockfile = true` for a while, so old and new Terraform versions respect the same lock, then drop the DynamoDB table once everyone and every pipeline is on 1.10 or newer.

## Takeaway

A private, versioned bucket, one key per stack, `use_lockfile = true`, and an IAM policy scoped to those keys. It takes ten minutes to set up and removes a whole class of "who has the latest state?" problems before they happen.
