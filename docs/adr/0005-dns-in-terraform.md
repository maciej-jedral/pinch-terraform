# 0005. DNS records in Terraform

- **Status:** Accepted (recorded retroactively on 2026-12-15)

## Context

The domain is at Porkbun ([meta ADR 0004](../../../docs/adr/0004-one-domain-split-by-subdomain.md)). Its
records should be code, without depending on the AWS account.

## Decision

DNS records live in `dns.tf`, managed with the `jianyuan/porkbun` provider.

## Alternatives considered

- **Route 53 hosted zone** — an AWS dependency that dies with the account.
- **Dashboard edits** — not reproducible.
- **`cullenmcdermott/porkbun` provider** — archived.

## Consequences

- An AWS rebuild updates the `api` record with a normal apply.
- Nobody edits records in the Porkbun dashboard.
