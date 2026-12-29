---
type: topic
tags: [devops]
updated: 2026-12-29
---

# devops_Databases & Storage

Part of [[devops_Start Here]].

## Overview
PostgreSQL and friends, running databases on Kubernetes, filesystems and disks, and backups (which are also an attack surface).

## ⭐ Start with these
- [[2021-05-14]] [Anatomy of a PostgreSQL Query Plan](https://arctype.com/blog/postgresql-query-plan-anatomy/) — *anatomy of a PostgreSQL query plan*
- [[2021-01-04]] [How to Adjust Linux Out-Of-Memory Killer Settings for PostgreSQ](https://www.percona.com/blog/2019/08/02/out-of-memory-killer-or-savior/) — *tuning the Linux OOM killer for PostgreSQL*
- [[2025-10-05]] [PostgreSQL SQL injection: Updating data without UPDATE](https://adeadfed.com/posts/updating-postgresql-data-without-update/) — *a PostgreSQL SQL injection that updates data without UPDATE*
- [[PagedOut_007.pdf#page=69|Visually Representing Your Backup Protocol]] – Haris Qazi (Harisfromcyber) · [[Paged Out 07]] — *the 3-2-1 backup rule, drawn*
- [[2023-10-29]] [Nine Ways to Lose Data Using Serverless Without Even Knowing It](https://www.serverlesslife.com/Nine_Ways_How_to_Lose_Data_Using_Serverless_Without_Even_Knowing.html) — *nine ways to lose data with serverless without knowing it*

## Sources
### PostgreSQL & SQL
- [[2021-05-14]] [Anatomy of a PostgreSQL Query Plan](https://arctype.com/blog/postgresql-query-plan-anatomy/)
- [[2021-11-12]] [Lesser Known PostgreSQL Features](https://hakibenita.com/postgresql-unknown-features)
- [[2020-10-15]] [PostgreSQL 13: LIMIT … WITH TIES](https://www.2ndquadrant.com/en/blog/postgresql-13-limit-with-ties/)
- [[2023-04-22]] [PostgreSQL Upgrade: Tricks With OID Columns and Extensions](https://www.percona.com/blog/postgresql-upgrade-tricks-with-oid-columns-and-extensions/)
- [[2021-01-04]] [How to Adjust Linux Out-Of-Memory Killer Settings for PostgreSQ](https://www.percona.com/blog/2019/08/02/out-of-memory-killer-or-savior/)
- [[2021-01-20]] [Simple Anomaly Detection Using Plain SQL](https://hakibenita.com/sql-anomaly-detection)
- [[2021-02-07]] [Introduction to Window Functions in SQL](https://khashtamov.com/en/sql-window-functions/)
- [[2022-07-06]] [You Should Use This to Visualize SQL Joins Instead of Venn Diagrams](https://towardsdatascience.com/you-should-use-this-to-visualize-sql-joins-instead-of-venn-diagrams-ede15f9583fc)
- [[PagedOut_007.pdf#page=35|Casting shade on your Postgres performance]] – Peter Bex · [[Paged Out 07]]
- [[2022-12-22]] [Postgres + Tailscale – A database you can trust with a simple VPN](https://www.crunchydata.com/blog/crunchy-bridge-with-tailscale)
- [[PagedOut_005.pdf#page=45|WebDev... in SQL ?]] – Ophir Lojkine · [[Paged Out 05]]
- [[PagedOut_009.pdf#page=54|The Hamburger Database Design Pattern]] – Corentin Plouët · [[Paged Out 09]]

### Databases on Kubernetes & clusters
- [[2020-11-27]] [Patroni cluster with Zookeeper in a docker swarm on a local machine](https://habr.com/en/post/527370/)
- [[2022-10-30]] [Using Percona Kubernetes Operators With K3s Part 1: Installation](https://www.percona.com/blog/2022/10/05/using-percona-kubernetes-operators-with-k3s-part-1-installation/)
- [[2022-02-10]] [Autoscaling Databa ses in Kubernetes for MongoDB, MySQL, and PostgreSQL](https://www.percona.com/blog/2021/06/23/autoscaling-databases-in-kubernetes-for-mongodb-mysql-and-postgresql/?twclid=11490314187977142273)
- [[2022-07-04]] [Moving MongoDB Cluster to a Different Environment with Percona Backup for MongoDB](https://www.percona.com/blog/moving-mongodb-cluster-to-a-different-environment-with-percona-backup-for-mongodb/)
- [[2022-10-05]] [MySQL in Microservices Environment](https://www.percona.com/blog/mysql-in-microservices-environments/)

### Gotchas & security
- [[2021-07-07]] [Thousands of Unauthenticated Databases Exposed on the Internet](https://redhuntlabs.com/blog/thousands-of-unauthenticated-databases-exposed-on-the-internet.html)
- [[2024-12-25]] [Redis CVE-2024-31449: How to Reproduce and Mitigate the Vulnerability](https://redrays.io/blog/redis-cve-2024-31449-how-to-reproduce-and-mitigate-the-vulnerability/)
- [[2026-05-04]] [MongoBleed: CVE-2025-14847 Memory Corruption in MongoDB. Your Database Talks Back](https://phoenix.security/mongobleed-vulnerability-cve-2025-14847/)
- [[2026-08-10]] [The SQL Server Unicode problem: why your data might not be what you think it is?](https://www.synacktiv.com/en/publications/the-sql-server-unicode-problem-why-your-data-might-not-be-what-you-think-it-is)
- [[PagedOut_006.pdf#page=73|Implicit Unicode behaviors in database string functions Alexandre ZANNI a.k.a. noraj]] – (pentester @ Synacktiv) · [[Paged Out 06]]
- [[2025-10-05]] [PostgreSQL SQL injection: Updating data without UPDATE](https://adeadfed.com/posts/updating-postgresql-data-without-update/)
- [[PagedOut_002_beta2.pdf#page=49|Turing-Complete SQL Injections with SQLVM]] – Keyhan Vakil · [[Paged Out 02]]
- [[2026-12-29]] [MariaDB Post-Auth RCE](https://brosu.dev/posts/mariadb-postauth-rce/)

### Filesystems & disks
- [[2026-05-14]] [Teaching ZFS about time](https://oshogbo.com/blog/86/)
- [[2022-03-06]] [File System Hacking: FAT32 Deep Dive](https://www.youtube.com/watch?v=giVfqICb2J4)
- [[2020-06-20]] [BTFS bittorrent filesystem](https://github.com/johang/btfs)
- [[2020-10-29]] [The Memory Process File System](https://github.com/ufrisk/MemProcFS)
- [[2023-10-23]] [NVMe: New Vulnerabilities Made Easy](https://www.cyberark.com/resources/all-blog-posts/nvme-new-vulnerabilities-made-easy)
- [[PagedOut_005.pdf#page=39|The Hitchhiker's Guide to Building a Distributed Filesystem in Rust. The beginning]] – Radu Marias · [[Paged Out 05]]
- [[PagedOut_005.pdf#page=41|The Hitchhiker’s Guide to Building an Encrypted Filesystem in Rust]] – Radu Marias · [[Paged Out 05]]
- [[PagedOut_008.pdf#page=28|Eliminating Serialization Cost using B-trees]] – Elias de Jong · [[Paged Out 08]]

### Backups
- [[PagedOut_007.pdf#page=69|Visually Representing Your Backup Protocol]] – Haris Qazi (Harisfromcyber) · [[Paged Out 07]]
- [[PagedOut_009.pdf#page=19|An off-line backup of your cryptographic key using playing cards]] – Stephen Hewitt · [[Paged Out 09]]
- [[2023-10-29]] [Nine Ways to Lose Data Using Serverless Without Even Knowing It](https://www.serverlesslife.com/Nine_Ways_How_to_Lose_Data_Using_Serverless_Without_Even_Knowing.html)
- [[2024-09-04]] [Exploiting Enterprise Backup Software For Privilege Escalation: Part One](https://northwave-cybersecurity.com/exploiting-enterprise-backup-software-for-privilege-escalation-part-one)
- [[2025-07-25]] [When Backups Open Backdoors: Accessing Sensitive Cloud Data via "Synology Active Backup for Microsoft 365"](https://modzero.com/en/blog/when-backups-open-backdoors-synology-active-backup-m365/)
- [[PagedOut_010.pdf#page=78|The Deletion Circuit-Breaker]] – Loreweavr · [[Paged Out 10]] — *a Google Drive desktop client deletes a 494 GB cloud mirror; why sync is not a backup*

## My notes
- 
