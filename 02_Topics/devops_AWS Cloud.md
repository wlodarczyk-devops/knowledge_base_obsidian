---
type: topic
tags: [devops]
updated: 2026-12-21
---

# devops_AWS Cloud

Part of [[devops_Start Here]].

## Overview
Everything in the vault about Amazon Web Services. Almost all of it comes from the [[News and Links archive]] and leans heavily toward **AWS security** (IAM, recon, attacks on AWS services, leaked keys). There is one hands-on networking article in [[Paged Out 02]]. Dates link to the archive day file; the URL is in that file.

## Key ideas
- **IAM is the center of AWS security.** Most tooling and research targets IAM policies, roles and enumeration.
- **Account and organization IDs leak more easily than people assume** ([[2024-03-23]], [[2024-08-31]]), and quiet enumeration is possible without CloudTrail noise ([[2025-12-18]]).
- **Leaked access keys are a recurring real-world problem:** mobile apps, PyPI packages and open S3 buckets ([[2021-05-10]], [[2023-01-10]], [[2025-12-02]]).

## Sources

### Paged Out!
- [[PagedOut_002_beta2.pdf#page=60|Peering AWS VPCs]] – step-by-step VPC peering between two VPCs (EC2 networking). [[Paged Out 02]]

### Learning, methodology & tools
- [[2026-04-22]] AWS Penetration Testing Guide: Techniques & Methodology
- [[2021-12-27]] List of open source tools for AWS security: defensive, offensive, auditing, DFIR
- [[2021-07-19]] Kontra AWS Top 10 (free interactive training)
- [[2023-03-08]] CloudGoat Vulnerable Lambda Scenario – walkthrough
- [[2021-12-23]] iam-vulnerable – Terraform to build your own vulnerable IAM lab
- [[2022-07-30]] Prowler – open-source AWS security assessment
- [[2020-08-02]] Cloudsplaining – AWS IAM security assessment tool
- [[2023-07-15]] IAMActionHunter – query AWS IAM permission policies
- [[2021-04-13]] Scanning AWS CDK-generated templates at build time (Bridgecrew)
- [[2022-04-03]] Burp Suite Extension: AWS Signer 2.0 · [[2023-07-02]] AWS Security Checks (Burp extension)
- [[2021-08-10]] awesome-iam – identity and access management knowledge for cloud platforms

### IAM, accounts & reconnaissance
- [[2024-03-23]] How to find the AWS Account ID of any S3 bucket
- [[2024-08-31]] NO_WILDCARD: discovering the Organization ID of any AWS account
- [[2025-03-29]] CVE-2025-0693: AWS IAM user enumeration
- [[2025-12-18]] Enumerating AWS the quiet way: CloudTrail-free discovery with Resource Explorer
- [[2025-01-04]] AWS Organizations defaults & pivoting
- [[2026-03-31]] Privilege escalation with SageMaker execution roles *(also in [[devops_MLOps]])*

### Attacks on AWS services
- [[2021-06-09]] XSS in the AWS Console
- [[2021-11-12]] Practical HTTP Header Smuggling: sneaking past reverse proxies to attack AWS (talk version: [[2022-02-02]])
- [[2022-09-18]] Attacking Firecracker: AWS' microVM monitor written in Rust
- [[2024-08-27]] Bucket Monopoly: breaching AWS accounts through shadow resources
- [[2024-08-15]] Custom DNS tunnelling via an AWS Lambda misconfiguration (pentest story)
- [[2024-12-07]] Fuzzing and bypassing the AWS WAF
- [[2025-07-25]] An Arrow to the Heel – attacking AWS Managed Active Directory
- [[2025-08-04]] Getting RCE in an AWS service (Amazon MWAA, managed Airflow) *(also in [[devops_MLOps]])*
- [[2023-11-22]] AWS IoT Core: a compromised device perspective
- [[2024-04-15]] Notes on AWS Nitro Enclaves: images and attestation (Trail of Bits)

### Leaked keys, threats & incidents
- [[2021-05-10]] Mobile apps exposing AWS keys affect 100M+ users
- [[2023-01-10]] I scanned every package on PyPI and found 57 live AWS keys
- [[2025-12-02]] Thousands of secrets found in open S3 buckets
- [[2021-03-25]] Subdomain takeover in AWS: making a PoC
- [[2022-05-05]] AWS targeted by a package backfill attack
- [[2023-02-19]] Malicious Google Ads phishing for AWS logins
- [[2023-09-21]] AMBERSQUID: cloud-native cryptojacking on AWS
- [[2024-02-24]] AWS Ransomware (DFIR)
- [[2020-06-20]] AWS suffers largest-ever DDoS (2.3 Tbps)
- [[2025-02-19]] Creating a C2 infrastructure on AWS (red team)

### Architecture & operations
- [[2023-07-17]] Remotely connect to instances without a public IP · Animated AWS architecture diagrams
- [[2022-01-02]] Extreme HTTP performance tuning: 1.2M req/s on a 4-vCPU EC2 instance
- [[2022-11-22]] The Distributed Computing Manifesto (Amazon, 1998)

## Open questions
-

## Related
[[Security & Hacking]] · [[Networks & SysAdmin]] · [[devops_MLOps]] · [[devops_re-invent_2026|devops_re:invent_2026]]
