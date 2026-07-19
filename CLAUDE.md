# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Terraform "AWS Landing Zone" reference layout under `landing-zone/`. It models a
hub-and-spoke, multi-account AWS environment: a network hub with a Transit Gateway,
per-application VPCs attached to that hub, centralized identity (AWS SSO), CI/CD +
backup automation, governance, and a standalone reusable EC2 VM module. There is no
application code, no test suite, and no linter config — this is infrastructure
definition only.

## Commands

All commands run from `landing-zone/` (the Terraform root module):

```bash
cd landing-zone
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

`deploy.sh` is just `terraform init && terraform plan -out=tfplan && terraform apply tfplan`
run unattended — it does **not** read CLI arguments despite the README's
`./deploy.sh mycompany prod us-east-1 us-west-2` example; all environment values come
from `terraform.tfvars`.

To validate/plan a single module in isolation, `cd` into it (e.g.
`landing-zone/modules/vm`) — each module is self-contained enough to `terraform init`
on its own, but note module-local `main.tf` files reference variables that only get
real values when the module is invoked from the root (see Known Issues below).

There are no automated tests, CI workflows, or linters (no `.tflint.hcl`, no
pre-commit config) in this repo. `buildspecs/buildspec-plan.yml` and
`buildspec-apply.yml` are AWS CodeBuild specs (not GitHub Actions) intended to be
wired into a CodePipeline; they just run `terraform init` + `plan`/`apply`.

## Architecture

Root module (`landing-zone/main.tf`) wires together five modules under
`modules/`, in this dependency order:

1. **`network-hub`** — one hub VPC + Transit Gateway (`aws_ec2_transit_gateway`) per
   region/environment. Application VPCs attach to this TGW rather than peering
   directly with each other. Optional VPN Gateway and cross-region TGW peering are
   feature-flagged via `enable_vpn_gateway` / `peer_transit_gateway_id`.
2. **`application-vpc`** — instantiated once per application (currently `web_app` and
   `api_service`, hardcoded as separate `module` blocks in root `main.tf`, not a
   `for_each` over `var.applications`). Each creates its own VPC with
   public/private/database subnet tiers, attaches to the hub's Transit Gateway, and
   builds a default security group whose ingress rules are driven by
   `network_segmentation.environment_isolation` ("strict" for prod, "moderate"
   otherwise) and `network_segmentation.cross_env_communication` (false for prod,
   true otherwise) — this is the mechanism behind the "Network Segmentation Rules"
   described in the README.
3. **`identity`** — AWS SSO instance + permission sets (`Admin`, `ReadOnly` by
   default), with managed-policy attachments computed via a `flatten()` over
   `permission_sets`.
4. **`automation`** — CodeCommit repos, a CI/CD artifacts S3 bucket, and an
   "immutable" backup bucket (S3 Object Lock, `GOVERNANCE` mode) with optional
   cross-region replication into a secondary-region DR bucket.
5. **`governance`** — currently a stub (see Known Issues).

Tagging is centralized: root `main.tf` builds `local.common_tags`
(Organization/Environment/CostCenter) once and every module receives it as
`common_tags` to merge into its own resource tags.

The **`vm`** module (`modules/vm/`) is independent of the landing zone stack — a
general-purpose EC2 instance module supporting N instances, existing-or-new VPC/subnet
by ID or by name lookup, existing-or-new key pairs, root + additional EBS volumes, a
separate "data volume" attached post-launch, and Elastic IPs. `vm_examples.tf` at the
repo root shows four usage patterns (single instance, multi-instance with data volume,
Windows with multiple EBS volumes, database servers with static IPs) — treat it as
living documentation of the module's variable surface, not something that's actually
applied by the root module.

## Known issues (non-functional parts as of now)

Several pieces of this repo are placeholders or inconsistent and will fail
`terraform validate`/`plan` if exercised as-is. Be aware of these before assuming a
plan failure is something you introduced:

- **`modules/governance/main.tf`** defines `resource "governance_resource" "governance"`,
  which is not a real Terraform/AWS resource type — the module is a stub.
- **`modules/automation/main.tf`** references `random_id.bucket_suffix` (no `random`
  provider or resource declared), `aws_iam_role.replication` (never defined), and a
  `provider = aws.secondary` alias that the root module never configures (root
  `main.tf` only declares the default `aws` provider, no secondary-region alias)
  — this module will not `terraform validate` cleanly.
- **Root `variables.tf`'s `applications` object type** only declares `name` and
  `vpc_cidr_base` per application, but `terraform.tfvars` (and the README's example)
  also set `environments` and `enable_multi_region` — Terraform's object type
  constraint will reject those extra attributes.
- No S3/remote backend is configured in `main.tf` despite the README describing one —
  state is local unless you add a `backend "s3" {}` block yourself.

When asked to make this repo actually deployable, treat fixing these as the starting
point rather than assuming the existing modules are known-good.
