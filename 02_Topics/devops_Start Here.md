---
type: topic
tags: [devops]
updated: 2026-12-21
---

# devops_Start Here

A curated DevOps / Cloud Engineer reading map built from everything in this vault: the [[News and Links archive]] (6,176 links) and [[Paged Out!]] issues 1–9. The focus is on curiosity: internals, unusual tools and real stories.

## Topics
- [[devops_Linux Internals]] (68 articles)
- [[devops_Shell & CLI]] (24 articles)
- [[devops_Networking]] (62 articles)
- [[devops_Containers & Kubernetes]] (49 articles)
- [[devops_CI-CD & Supply Chain]] (53 articles)
- [[devops_IaC, GitOps & Nix]] (13 articles)
- [[devops_Security Hardening]] (58 articles)
- [[devops_Observability & Performance]] (32 articles)
- [[devops_Databases & Storage]] (37 articles)
- [[devops_AWS Cloud]]
- [[devops_re-invent_2026|devops_re:invent_2026]] – AWS re:Invent 2026 news (from the web)
- [[devops_Multi-Cloud]] (42 articles)
- [[devops_MLOps]]
- [[devops_War Stories & History]] (37 articles)

## 🧠 20 unusual things worth knowing
- **Writing to read-only memory via /proc/self/mem**: [[2021-05-22]] [Linux Internals: How /proc/self/mem writes to unwritable memory](https://offlinemark.com/2021/05/12/an-obscure-quirk-of-proc/)
- **Hiding a process with a bind mount**: [[2024-11-11]] [Hiding Linux Processes with Bind Mounts](https://righteousit.com/2024/07/24/hiding-linux-processes-with-bind-mounts/)
- **The mysterious '1' in ptrace(PTRACE_TRACEME, 0, 1, NULL)**: [[PagedOut_008.pdf#page=89|What's the deal with "1" in ptrace(PTRACE_TRACEME, 0, 1, NULL)?]] – dynaspinner64 · [[Paged Out 08]]
- **Running a program without calling execve**: [[PagedOut_005.pdf#page=57|Execve(2)-less dropper to annoy security engineers]] – Hugo Blanc · [[Paged Out 05]]
- **Containers in 500 lines of code**: [[2022-03-14]] [Linux containers in 500 lines of code](https://blog.lizzie.io/linux-containers-in-500-loc.html)
- **Bitsquatting: random RAM bit flips that hijack DNS**: [[2021-03-07]] [Bitsquatting: DNS Hijacking without exploitatio](http://dinaburg.org/bitsquatting.html)
- **DOOM in 2,000 DNS records**: [[2026-03-27]] [Can it Resolve DOOM? Game Engine in 2,000 DNS Records](https://blog.rice.is/post/doom-over-dns/)
- **What came first: the CNAME or the A record?**: [[2026-01-25]] [What came first: the CNAME or the A record?](https://blog.cloudflare.com/cname-a-record-order-dns-standards/)
- **The SSH usernames bots actually try**: [[PagedOut_005.pdf#page=58|Hackers' Favorite SSH Usernames: A Top 320 Ranking]] – Szymon Morawski · [[Paged Out 05]]
- **A PAM backdoor in 5 lines**: [[2022-06-08]] [Creating a backdoor in PAM in 5 line of code](https://0x90909090.blogspot.com/2016/06/creating-backdoor-in-pam-in-5-line-of.html)
- **Queueing theory for worker pool sizes**: [[PagedOut_008.pdf#page=57|Stop Guessing Worker Counts]] – Ziad Hassan · [[Paged Out 08]]
- **Uber cut logging costs 169x**: [[2023-02-27]] [Uber Reduces Logging Costs by 169x Using Compressed Log Processor (CLP)](https://www.infoq.com/news/2022/11/uber-compressed-log-processor/)
- **When 0 ≠ 0 in C**: [[PagedOut_008.pdf#page=52|Integer comparison is not deterministic]] – John Nikolaides · [[Paged Out 08]]
- **The xz backdoor in one page**: [[PagedOut_004_beta1.pdf#page=64|XZ Outbreak (CVE-2024-3094)]] – Thomas Roccia · [[Paged Out 04]]
- **Hijacking GitHub repos by delete-and-restore**: [[2022-12-20]] [Hijacking GitHub Repositories by Deleting and Restoring Them](https://blog.nietaanraken.nl/posts/gitub-popular-repository-namespace-retirement-bypass/)
- **A shell inside Google Cloud SQL**: [[2020-08-22]] [How to contact Google SRE: Dropping a shell in cloud SQL](https://offensi.com/2020/08/18/how-to-contact-google-sre-dropping-a-shell-in-cloud-sql/)
- **Servers in liquid baths**: [[2021-04-07]] [Microsoft is now submerging servers into liquid baths](https://www.theverge.com/2021/4/6/22369609/microsoft-server-cooling-liquid-immersion-cloud-racks-data-centers)
- **A casino hacked via a fish-tank thermometer**: [[2021-04-17]] [A Casino Gets Hacked Through a Fish-Tank Thermometer](https://www.entrepreneur.com/article/368943)
- **Booting from a vinyl record**: [[2020-11-23]] [Booting from a vinyl record](http://boginjr.com/it/sw/dev/vinyl-boot/)
- **Linux running inside a GPU pixel shader**: [[PagedOut_009.pdf#page=45|Linux in a Pixel Shader]] – pi · [[Paged Out 09]]

## How this was made
Keyword search over all titles/URLs (≈1,400 candidates), then hand-picked on 2026-12-21. Archive entries were judged by their titles (the articles weren't opened), so check before quoting. Ask Claude to *summarize any article* or to *add more to a devops_ topic*.
