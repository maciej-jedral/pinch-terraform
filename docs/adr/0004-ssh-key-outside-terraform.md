# 0004. SSH key generated outside Terraform

- **Status:** Accepted (recorded retroactively on 2026-12-15)

## Context

The box needs an SSH key pair.

## Decision

Key pairs are generated on the laptop; Terraform receives only public keys.

## Alternatives considered

- **`tls_private_key` in Terraform** — the private key would be stored in state.

## Consequences

- No private keys in Terraform state.
