# Creating a Private Subnet

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Creating a Private Subnet](https://nextwork.ai/projects/4e96e29d-98b8-551e-ae93-da39c36e30fd) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › Cloud & AWS Networking  
**Status:** ✅ Completed

## Overview

Part 3 of the VPC series. A private subnet is one whose route table has no path to the internet gateway. A dedicated NACL that only admits traffic from the public subnet locks it down further.

## Summary

Deployed for real on AWS: a private subnet with its own route table (no internet route) and a NACL that only admits the public subnet. 11/11 checks passed against the live account, then everything was torn down.

The checks behind this are in [`docs/verification.txt`](docs/verification.txt).

## Skills & tools

Amazon VPC, Subnets, CIDR, Terraform, Infrastructure as Code, boto3, moto (AWS mock), Private subnets, Defense in depth

## What I built

- `main.tf`: Parts 1–2, plus private subnet 10.0.1.0/24, a private route table, and a private NACL limited to 10.0.0.0/24.
- `checks.py`: confirms no 0.0.0.0/0 route, no auto public IP, and that the NACL only admits the public subnet.

## How to run

```bash
pip install -r requirements-dev.txt   # moto (local AWS mock) + boto3
./local-test.sh                       # terraform apply against the mock, run checks.py, then destroy

# Real AWS (costs money; use your own IAM user/profile):
terraform init && terraform apply      # mock_endpoint defaults to "" = real AWS
terraform destroy                      # clean up when done
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](docs/verification.txt).

```bash
PATH=/workspace/nextwork-portfolio/.venv/bin:$PATH TF_PLUGIN_CACHE_DIR=/workspace/nextwork-portfolio/tf-plugin-cache ./local-test.sh
```

## Real AWS deployment (2026-12-02)

I deployed this project to a real, dedicated AWS learning account (us-east-1, kept separate from everything else I run), checked it, captured the output, and tore it all down right after. Every resource carried the tag `Project=nextwork-creating-a-private-subnet` so I could prove nothing was left behind.

How I ran it: `./real-aws-run.sh` (in this repo) does `terraform init/apply` with my AWS profile, runs `checks.py` against the real account, runs `real-extra.sh` for the live tests, and then always runs `terraform destroy`, even if a step fails.

**Evidence** (excerpt; the full, sanitized transcript is in [`docs/aws-real-run.txt`](docs/aws-real-run.txt), with the account ID redacted):

```text
$ python3 checks.py   (against the real account)
ALL 11 CHECKS PASSED
```

### Teardown

Resources were up from 19:21 to 19:22 CST on 2026-12-02, then destroyed and verified gone:

```text
=== TEARDOWN 2026-12-02 19:22 CST ===
$ terraform destroy -auto-approve -input=false -no-color -var project_tag=nextwork-creating-a-private-subnet
Destroy complete! Resources: 11 destroyed.
$ terraform state list   (should be empty)
$ aws resourcegroupstaggingapi get-resources --tag-filters Key=Project,Values=nextwork-creating-a-private-subnet
```

### Cost

Estimated cost of the real run: **$0.00 (networking objects only, no hourly resources)**. The account has a $50/month budget with email alerts at $5, $20 and $40, and the whole AWS series is logged in a private spend ledger.

---

Original project: <https://nextwork.ai/projects/4e96e29d-98b8-551e-ae93-da39c36e30fd> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).
