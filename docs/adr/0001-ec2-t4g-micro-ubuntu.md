# 0001. EC2 t4g.micro with Ubuntu 24.04 on a Free-plan account

- **Status:** Accepted (recorded retroactively on 2026-12-15)

## Context

The backend needs one small always-on box. The AWS account is on the Free plan: it cannot be billed, and it
auto-closes ~2027-03-14.

## Decision

A `t4g.micro` Ubuntu 24.04 arm64 instance in the default VPC with an Elastic IP, a security group open on
22/80/443, and cloud-init that installs Docker and authorises the CI deploy key. A Budgets alert fires at
$15 gross. The account is never upgraded to Paid.

## Alternatives considered

- **Lightsail** — no path to VPC or ECS.
- **Amazon Linux 2023** — no Docker Compose plugin package.

## Consequences

- The whole AWS side must be rebuilt on a fresh account before ~2027-03-14 (new Elastic IP; the `api` DNS
  record follows it).
- Data and DNS live outside AWS so they survive that
  ([meta ADR 0005](../../../docs/adr/0005-neon-free-tier-postgres.md), [0005](0005-dns-in-terraform.md)).
