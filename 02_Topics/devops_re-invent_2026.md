---
type: topic
tags: [devops, aws, reinvent]
aliases: ["devops_re:invent_2026", "re:Invent 2026"]
updated: 2026-12-22
---

# devops_re:invent_2026

Part of [[devops_Start Here]] · see also [[devops_AWS Cloud]], [[devops_MLOps]]

> [!warning] Source: the web, not this vault
> Nothing in the vault covered re:Invent 2026, so this note is built from web sources read on 2026-12-22 (listed at the bottom). Sources often disagree on **preview vs. GA**. The status shown here is the one AWS's own news page or the launch title states. Check the linked AWS page before relying on an item.

## Overview
**AWS re:Invent 2026** ran in Las Vegas in the week of **30 Nov – 4 Dec 2026**, with 60,000+ attendees according to AWS. Press coverage places Matt Garman's CEO keynote on **1 December** (OpenAI's Sam Altman appeared on stage). The dominant theme was **AI agents**: models for agents, identity and guardrails for agents, and agents doing operations work. For platform engineers, the most useful news is in the long tail: Lambda, EKS, CloudFormation, CloudWatch, networking and storage.

## ⭐ Most useful for DevOps / platform work
- **AWS Lambda customer-managed runtimes**: platform teams control runtime contents and updates centrally.
- **Amazon EKS Auto Mode pod rightsizing** *(preview)*: automatically right-sizes pods to cut compute cost.
- **AWS CloudFormation**: 206 new resource types, default quota raised to 300,000 stacks per account, StackSets progress visibility. Also **AWS CDK Blocks** reached **GA**.
- **Amazon CloudWatch**: free basic OpenTelemetry enrichment, 30-day PromQL query window, EKS add-on telemetry filtering, and [Observations for proactive incident detection](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-observations-preview/) *(preview)*.
- **AWS Ops Agent** [code change risk analysis](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/) *(GA)*: an agent that assesses the risk of a code change before you deploy it.
- **Amazon EBS**: Adaptive Volumes (you pay for storage used rather than provisioned size), multi-AZ volumes, and TRIM for all volume types.
- **IAM Access Troubleshooter** for debugging "access denied", and **STS GetScopedCredentials** for scoping permissions down at runtime.

## Headline announcements (keynote)
### Models & agents
- **[Amazon Ergo](https://www.aboutamazon.com/amazon-ergo)**: a fast, low-cost open-weight frontier model for software engineering and agent work. It runs at 400+ output tokens/s on Bedrock (served on Trainium3) and is also in Kiro.
- **[Claude Managed Agents for Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)** *(preview)* and **[AWS AI Factories](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents)**: Anthropic and OpenAI models running in customers' own data centers.
- **OpenAI models on Bedrock**: the Daybreak Red/Blue GPT-6 family. *(Model names differ between sources.)*

### Agent governance & security
- **[AWS Greenlight](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)** *(preview)*: rules written in natural language are turned into deterministic, automated-reasoning checks that agents must follow.
- **[AWS IAM for agents](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)** *(preview)*: a verifiable identity for every agent and sub-agent. **[EKS](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/)** supports it too *(preview)*.
- **[Amazon Bedrock Gateway + smart routing](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)** *(gated preview)*: dollar spending limits per user, group or IAM role. Requests stop at the limit, changes are logged in CloudTrail, and each request is routed to the best-fit model.
- **[AWS Continuum](https://www.aboutamazon.com/news/aws/aws-continuum-end-to-end-security-ai-agents)**, AWS's autonomous security service:
  - [continuous penetration testing](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/) *(GA)*
  - [software supply chain](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-blocking-preview/) *(preview)*
  - [threats](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-threats-gated-preview/) and [agents](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/) *(gated preview)*
- **[AWS Assurance](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/)**: AI-powered compliance monitoring and audit readiness.
- **[Project C2](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)** *(limited access)*: agentic AI plus automated reasoning to find bugs. AWS reports 800+ bugs found in 22 open-source projects.

### Compute & silicon
- **[Graviton5](https://www.aboutamazon.com/news/aws/aws-graviton-5-cpu-amazon-ec2)** instances: X9g/X9gd (memory), X9gdz (high-frequency), I9g/I9ge (storage), C9gn *(preview)* and T9g.
- **[Trainium3SR and Nitro v7](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)**: Trainium3 paired with a new SRAM-based inference chip. Trainium4 is slated for 2027.
- **[EC2 P7-VeraRubin UltraServers & P7-Rubin](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/)**, NVIDIA Vera Rubin instances. *(Status unclear: one source says GA, another just "launching".)*
- **[EC2 at the edge](https://aws.amazon.com/about-aws/whats-new/2026/11/announces-Amazon-EC2-at-the-edge-preview/)** *(gated preview)*.

### Data & analytics
- **[Amazon Athena powered by DuckDB](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries)** *(preview)*: the first AWS analytics service built on DuckDB, with DuckDB planned for EMR and Redshift through 2027. A Redshift extension for DuckDB was also listed.
- **[AWS Context](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)** *(GA)*: a free context graph and semantic layer over Aurora, RDS, DynamoDB, Athena, Redshift and S3 Tables, so agents share one governed view of your data.
- **Aurora**: [PostgreSQL database branching](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/), [data groups for multi-tenancy](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/), [MySQL cluster groups](https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-database-cluster-groups-amazon-aurora-mysql-preview/), and [S3 Tables integration](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/) *(all preview)*.

### Developer tools
- **[AWS Amplify, reintroduced](https://www.aboutamazon.com/news/aws/what-is-aws-amplify)**: web apps live in under a minute.
- **[Kiro Crew](https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise)**: a shared Kiro AI-agent workspace for teams.

## Everything else relevant to DevOps, by area
*Item names follow the launch titles listed on Cloud Changelog. Status is shown only where the title states it.*

**Compute & networking**
- EC2 performance status checks and new Detailed Monitoring utilization metrics
- Capacity Blocks search across instance types and Regions
- Cost Optimization Hub can stop idle instances
- Route 53: AZ affinity routing, health checks for private endpoints, Advanced Hosted Zones, public DNS fallback for private zones, DNS Firewall automated allow-lists
- Transit Gateway native integration with Gateway Load Balancer
- NLB mutual TLS
- ELB for Envoy *(GA)*
- 99.999% SLA for cross-Region VPC/TGW/Cloud WAN traffic
- Cloud WAN Policy Dry Run
- Network Firewall automated Internet firewall *(preview)* and explicit proxy with NAT Gateway association
- CloudFront Functions network calls and HTTP/2 to origins
- Site-to-Site VPN post-quantum key exchange
- AWS Interconnect: multicloud with Azure *(GA)*, last mile with AT&T and Megaport *(GA)*

**Containers & serverless**
- EKS Auto Mode pod rightsizing *(preview)*
- EKS Hybrid Nodes price cut for large hosts
- ECR global auth tokens and replication of image deletions
- ECS Action Logs expanded
- ACM certificates in the Workload Credentials Provider for containers
- Lambda: customer-managed runtimes, OpenTelemetry tracing for durable functions, 30-minute timeout for Event Functions, scale-to-zero and GPU instances on Lambda Managed Instances, SQS FIFO batches up to 10,000, Node.js 26 and Python 3.15
- API Gateway REST API JWT authorizers and API Portal
- EventBridge webhook events and MSK as a target

**Storage & databases**
- EBS Adaptive Volumes, multi-AZ volumes, TRIM for all volume types, extra KMS keys on snapshots
- S3: Intelligent-Tiering as the default storage class, up to 2× read request rate, reading in-progress multipart uploads, replication exclusions
- AWS Backup: incremental DynamoDB backups, logically air-gapped vaults for RDS
- RDS fast storage volume initialization
- Aurora DSQL: multi-Region peering across continents, audit logging
- Aurora clusters can move to a different VPC

**Observability & operations**
- CloudWatch Omni: agent SLOs and cost, PagerDuty integration, Azure logs/metrics/traces
- CloudWatch profiles *(preview)*
- EKS Container Insights monitoring for open-source Kubernetes tools
- VPC Flow Logs with EKS metadata
- Managed Prometheus raised to 2B active metrics per workspace
- Systems Manager Cloud Extensions *(GA)*, and Systems Manager Automation for Azure and GCP
- AWS Ops Agent: [constellations for cross-team incidents](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-constellations/), [directed mitigation plans](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-directed-mitigation-plans/), [FinOps](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) *(preview)*, [networking](https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-AWS-ops-agent-for-networking-preview/) *(preview)*
- AWS DevOps Agent: sandboxes, two-way Slack/Teams chat
- AWS Config managed conformance packs

**IaC & developer tools**
- CloudFormation: 206 new types, 300k-stack quota, StackSets updates, expanded proactive controls
- AWS CDK Blocks *(GA)*
- CodeDeploy agent for macOS, and CodeDeploy can suspend Auto Scaling processes
- AppConfig manages AI model and prompt configuration
- Agentic account creation for coding harnesses
- Open-source Terraform provider for Amazon Connect

**Security & identity**
- AWS Credential Daemon *(preview)*, IAM Credential Broker *(public preview)*
- IAM Roles Anywhere aliases
- Sign-in duration configurable up to 90 days
- Secrets Manager managed external secrets (Auth0, Okta, Palo Alto)
- KMS key sharing via AWS RAM
- ACM Essentials and Pro plans
- Security Hub: detects vulnerable software running on EC2, covers GCP
- Inspector runtime reachability for ECR/EC2
- WAF: automated API endpoint discovery and simplified pricing

**Cost**
- [AI cost governance](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/) in Billing and Cost Management
- Data Hub *(preview)*
- Standardized cost columns in CUR 2.0
- Pricing Calculator API
- Split Cost Allocation Data for S3

## ⏰ Deadlines mentioned
- Claude Opus 4.1 on Bedrock end of life: **8 Jan 2027**
- X-Ray SDKs and daemon end of support: **25 Feb 2027**
- Claude Sonnet 4.5 on Bedrock end of life: **8 Apr 2027**

## Where sources disagree
- **Status:** Greenlight, IAM for agents, Bedrock Gateway and Athena-on-DuckDB are "preview" or "gated preview" in launch titles, but "launches" in the community keynote summary. One summary even calls the whole of Continuum GA; only the pen-testing part is GA.
- **Graviton5 instance names** and **AWS Glue Graviton savings** (30% vs. 34%) differ between sources.
- **DuckDB in Redshift/EMR** is described both as shipped and as "over the next year".

## Sources
- [AWS re:Invent 2026: AI innovations, AWS news and launches](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates): AWS's official news page, updated 4 Dec 2026; the launch links above come from here
- [AWS re:Invent 2026 recap by service – Cloud Changelog](https://cloudchangelog.com/reinvent-2026): independent, not affiliated with AWS; source of the by-area list
- [AWS re:Invent 2026 Matt Garman Keynote Summary](https://builder.aws.com/content/3MuavBixZrml5VzhC5KhjHYyF8g/aws-reinvent-2026-matt-garman-keynote-summary): community summary on AWS Builder Center
- [AWS re:Invent 2026: all the news from the keynote – ITPro](https://www.itpro.com/it-infrastructure/live/aws-re-invent-2026-all-the-news-updates-and-announcements-from-the-day-one-keynote)
- [31 Announcements from Matt Garman's re:Invent 2026 Keynote – Logicata](https://www.logicata.com/blog/31-announcements-aws-reinvent-2026-keynote/)
- Session recordings: [AWS re:Invent on-demand](https://aws.amazon.com/events/reinvent/on-demand/)

## My notes
-
