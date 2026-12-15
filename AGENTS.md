# pinch-terraform — agent notes

Read the meta repo's `AGENTS.md` first. Decisions and their reasons: `docs/adr/` here and `../docs/adr/`
in the meta repo. How-to: `README.md`.

## Rules

- **Plan, review, apply**: `./tf plan -out=x.tfplan` → the user reviews → `./tf apply x.tfplan`. Never a
  blind apply.
- **Never edit DNS in the Porkbun dashboard**, and never accept Vercel's "use our nameservers" offer: it
  would take the `api` record away from Terraform.
- **Never upgrade the AWS account to Paid.**

## Current state

- **AWS Free-plan account** (cannot bill; auto-closes ~2027-03-14): `t4g.micro` Ubuntu 24.04 arm64 in the
  default VPC, Elastic IP `63.182.98.240`, SG 22/80/443, cloud-init installs Docker and authorises the CI
  deploy key, Budgets alert at $15 gross. State in S3 (`bootstrap/`), IAM user `terraform` with a scoped
  policy.
- **Neon** free-tier Postgres (Frankfurt, PG 18, project `small-bird-75248934`) and **Porkbun** DNS
  records (`dns.tf`, provider `jianyuan/porkbun`) live outside AWS on purpose.
- **Domain** `pinchapp.fyi` at Porkbun: auto-renew off, no card on file, expires ~2027-09-18.
