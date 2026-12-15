# 0002. Terraform in Docker with S3 state

- **Status:** Accepted (recorded retroactively on 2026-12-15)

## Context

Infrastructure is code, and nothing runs on the host
([meta ADR 0002](../../../docs/adr/0002-docker-only-local-development.md)).

## Decision

Terraform 1.16 runs through the `./tf` Docker wrapper. State is in S3 (created by `bootstrap/`), locked with
`use_lockfile`.

## Alternatives considered

- **OpenTofu** — documentation and examples are Terraform-first.
- **DynamoDB locking** — native S3 locking is enough.

## Consequences

- Changes go `./tf plan -out=x.tfplan` → review → `./tf apply x.tfplan`; never a blind apply.
