---
type: topic
tags: [devops]
updated: 2026-12-21
---

# devops_Multi-Cloud

Part of [[devops_Start Here]].

## Overview
Cloud beyond AWS: Azure/Entra ID, Google Cloud, Cloudflare and general cloud security and incident response. For AWS see [[devops_AWS Cloud]].

## ⭐ Start with these
- [[2020-08-22]] [How to contact Google SRE: Dropping a shell in cloud SQL](https://offensi.com/2020/08/18/how-to-contact-google-sre-dropping-a-shell-in-cloud-sql/) — *'How to contact Google SRE': a researcher dropped a shell in Cloud SQL*
- [[2021-07-02]] [Google Compute Engine GCE VM takeover via DHCP flood - gain root access by getting SSH keys added by google_guest_agent](https://github.com/irsl/gcp-dhcp-takeover-code-exec) — *taking over a GCE VM via a DHCP flood*
- [[2021-04-07]] [Microsoft is now submerging servers into liquid baths](https://www.theverge.com/2021/4/6/22369609/microsoft-server-cooling-liquid-immersion-cloud-racks-data-centers) — *Microsoft submerging servers in liquid baths*
- [[2025-03-01]] [How We Cracked a 512-Bit DKIM Key for Less Than $8 in the Cloud](https://dmarcchecker.app/articles/crack-512-bit-dkim-rsa-key) — *cracking a 512-bit DKIM key for under $8 of cloud compute*
- [[2025-11-04]] [The 4TB time bomb: when EY's cloud went public (and what it taught us)](https://www.neosecurity.nl/blog/ey-data-leak-4tb-sql-server-backup) — *the 4 TB 'time bomb' when EY's cloud storage went public*

## Sources
### Start here
- [[2021-03-01]] [A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev](https://github.com/ripienaar/free-for-dev)
- [[2022-02-18]] [Awesome Cloud Security Resources](https://github.com/4ndersonLin/awesome-cloud-security)
- [[2020-12-01]] [cloudquery transforms your cloud infrastructure into queryable SQL tables](https://github.com/cloudquery/cloudquery)
- [[2021-07-11]] [Multi-Cloud Security Auditing Tool](https://github.com/nccgroup/ScoutSuite)
- [[2022-05-15]] [Awesome cloud enumerator](https://github.com/0xsha/CloudBrute)
- [[2022-12-20]] [Confidential computing - the missing link in cloud data protection](https://ledidi.com/blog/confidential-computing-the-missing-link-in-cloud-data-protection)

### Google Cloud
- [[2022-12-04]] [GCP Penetration Testing Notes](https://0xd4y.com/2022/10/01/GCP-Penetration-Testing-Notes/)
- [[2024-10-02]] [Privilege Escalation in Google Cloud Platform – Part 1 (IAM)](https://rhinosecuritylabs.com/gcp/privilege-escalation-google-cloud-platform-part-1/)
- [[2023-02-11]] [Threat Modelling Cloud Platform Services by Example: Google Cloud Storage](https://research.nccgroup.com/2023/01/31/threat-modelling-cloud-platform-services-by-example-google-cloud-storage/)
- [[2020-08-22]] [How to contact Google SRE: Dropping a shell in cloud SQL](https://offensi.com/2020/08/18/how-to-contact-google-sre-dropping-a-shell-in-cloud-sql/)
- [[2021-07-02]] [Google Compute Engine GCE VM takeover via DHCP flood - gain root access by getting SSH keys added by google_guest_agent](https://github.com/irsl/gcp-dhcp-takeover-code-exec)
- [[2022-01-31]] [Fixing the Unfixable: Story of a Google Cloud SSRF](https://bugs.xdavidhu.me/google/2021/12/31/fixing-the-unfixable-story-of-a-google-cloud-ssrf/)
- [[2026-06-27]] [StubZero: $148,337 RCE in Google Cloud Production](https://brutecat.com/articles/google-cloud-rce/)
- [[2023-05-10]] [Google Cloud Platform Exfiltration: A Threat Hunting Guide](https://www.mitiga.io/blog/google-cloud-platform-exfiltration-a-threat-hunting-guide)
- [[2023-02-11]] [Incident Response in Google Cloud: Forensic Artifacts](https://blog.sygnia.co/incident-response-in-google-cloud-forensic-artifacts)

### Azure & Entra ID
- [[2022-04-15]] [Azure Security Resources and Notes](https://github.com/rootsecdev/Azure-Red-Team)
- [[2021-08-20]] [Awesome Azure Penetration Testing](https://github.com/Kyuu-Ji/Awesome-Azure-Pentest)
- [[2023-05-08]] [Untangling Azure Active Directory Principals & Access Permissions](https://csandker.io/2022/10/19/Untangling-Azure-Permissions.html)
- [[2022-09-26]] [Azure Attack Paths](https://cloudbrothers.info/azure-attack-paths/)
- [[2022-01-08]] [Azure Privilege Escalation via Azure API Permissions Abuse](https://posts.specterops.io/azure-privilege-escalation-via-azure-api-permissions-abuse-74aee1006f48)
- [[2023-03-28]] [Escalating Privileges with Azure Function Apps](https://www.netspi.com/blog/technical/cloud-penetration-testing/azure-function-apps/)
- [[2021-09-15]] [“Secret” Agent Exposes Azure Customers To Unauthorized Code Execution](https://www.wiz.io/blog/secret-agent-exposes-azure-customers-to-unauthorized-code-execution)
- [[2025-01-14]] [Azure CLI Token Leak](https://binsec.no/posts/2024/11/az-cli-acr-token-leak)
- [[2025-10-13]] [One Token to rule them all - obtaining Global Admin in every Entra ID tenant via Actor tokens](https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/)
- [[2025-12-08]] [Public Disclosure: Backdooring Managed Identities via Azure API Management](https://dazesecurity.io/blog/apimMIVuln)
- [[2026-10-01]] [Exploiting Azure IMDS](https://cyberdom.blog/exploiting-azure-imds/)
- [[2020-10-17]] [Honeytokens using Azure Keyvaults](https://zolder.io/2020/10/15/honeytokens-azure-keyvaults/)

### Cloud logging & incident response
- [[2024-10-06]] [Cloud Logging Tips and Tricks](https://www.wiz.io/blog/cloud-logging-tips-and-tricks)
- [[2025-04-10]] [Cloud Incident Readiness: Key logs for cloud incidents](https://www.invictus-ir.com/news/cloud-incident-readiness-key-logs-for-cloud-incidents)
- [[2024-06-26]] [Dude, Where’s My Audit Logs?](https://ericonidentity.com/2023/08/29/dude-wheres-my-audit-logs/)
- [[2024-12-19]] [Azure Detection Engineering: Log idiosyncrasies you should know about](https://tracebit.com/blog/azure-detection-engineering-log-idiosyncrasies-you-should-know-about)
- [[2024-09-18]] [Entra ID monitoring and alerting - are you doing the basics?](https://securediam.com/f/entra-id-monitoring-and-alerting---are-you-doing-the-basics)
- [[2026-10-23]] [CloudKeyVaultEvents: Azure Key Vault Logs, Schema and KQL Hunting](https://kqlquery.com/posts/cloudkeyvaultevents/)

### Cloudflare & edge
- [[2024-08-17]] [Durable Objects (DO) — Unlimited single-threaded servers spread across the world](https://www.lambrospetrou.com/articles/durable-objects-cloudflare/)
- [[2024-10-14]] [Hacking misconfigured Cloudflare R2 buckets: a complete guide](https://blog.intigriti.com/hacking-tools/hacking-misconfigured-cloudflare-r2-buckets-a-complete-guide)
- [[2026-01-25]] [Cloudflare Zero-day: Accessing Any Host Globally](https://fearsoff.org/research/cloudflare-acme)

### Threats & stories
- [[2023-05-24]] [Unmasking GUI-Vil: Financially Motivated Cloud Threat Actor](https://permiso.io/blog/s/unmasking-guivil-new-cloud-threat-actor/)
- [[2025-08-26]] [MURKY PANDA: A Trusted-Relationship Threat in the Cloud](https://www.crowdstrike.com/en-us/blog/murky-panda-trusted-relationship-threat-in-cloud/)
- [[2025-11-04]] [The 4TB time bomb: when EY's cloud went public (and what it taught us)](https://www.neosecurity.nl/blog/ey-data-leak-4tb-sql-server-backup)
- [[2025-03-01]] [How We Cracked a 512-Bit DKIM Key for Less Than $8 in the Cloud](https://dmarcchecker.app/articles/crack-512-bit-dkim-rsa-key)
- [[2021-04-07]] [Microsoft is now submerging servers into liquid baths](https://www.theverge.com/2021/4/6/22369609/microsoft-server-cooling-liquid-immersion-cloud-racks-data-centers)
- [[2020-09-21]] [We're transforming a monolithic COBOL app to a serverless java app](https://www.twitch.tv/videos/710471908)

## My notes
- 
