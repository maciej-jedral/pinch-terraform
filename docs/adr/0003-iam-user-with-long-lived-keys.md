# 0003. IAM user with long-lived keys

- **Status:** Accepted (recorded retroactively on 2026-12-15)

## Context

Terraform needs AWS credentials in a single-user account.

## Decision

An IAM user `terraform` with a scoped policy and long-lived access keys.

## Alternatives considered

- **IAM Identity Center / OIDC** — more setup than a single-user account needs.

## Consequences

- The keys are a long-lived secret on the laptop.
