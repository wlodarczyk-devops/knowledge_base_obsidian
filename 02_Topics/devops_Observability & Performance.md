---
type: topic
tags: [devops]
updated: 2026-12-21
---

# devops_Observability & Performance

Part of [[devops_Start Here]].

## Overview
SRE practice, logging and tracing, debugging, and performance thinking. Several of these are the 'aha' kind of article.

## ⭐ Start with these
- [[2023-02-27]] [Uber Reduces Logging Costs by 169x Using Compressed Log Processor (CLP)](https://www.infoq.com/news/2022/11/uber-compressed-log-processor/) — *how Uber cut logging costs 169x*
- [[PagedOut_008.pdf#page=57|Stop Guessing Worker Counts]] – Ziad Hassan · [[Paged Out 08]] — *size worker pools with M/M/c queueing theory instead of guessing*
- [[2021-05-01]] [Infographics: Operation Costs in CPU Clock Cycles](http://ithare.com/infographics-operation-costs-in-cpu-clock-cycles/) — *an infographic of what operations cost in CPU cycles*
- [[2020-07-03]] [The logging framework isn't a bottleneck, and other lies your laptop tells you](https://tech.davis-hansson.com/p/tower/) — *'the logging framework isn't a bottleneck, and other lies your laptop tells you'*
- [[2021-08-01]] [The Best Debugging Story I’ve Ever Heard](https://patrickthomson.tumblr.com/post/2499755681/the-best-debugging-story-ive-ever-heard) — *'The Best Debugging Story I've Ever Heard'*

## Sources
### SRE & production practice
- [[2021-08-10]] [Practical Guide to SRE: Using SLOs to Increase Reliability](https://rootly.io/blog/practical-guide-to-sre-using-slos-to-increase-reliability)
- [[2023-05-10]] [Migrating Critical Traffic At Scale with No Downtime — Part 1](https://netflixtechblog.com/migrating-critical-traffic-at-scale-with-no-downtime-part-1-ba1c7a1c7835)
- [[2023-02-27]] [Uber Reduces Logging Costs by 169x Using Compressed Log Processor (CLP)](https://www.infoq.com/news/2022/11/uber-compressed-log-processor/)
- [[2020-07-03]] [The logging framework isn't a bottleneck, and other lies your laptop tells you](https://tech.davis-hansson.com/p/tower/)
- [[2023-09-29]] [Incident Response Playbooks](https://github.com/LetsDefend/incident-response-playbooks)

### Tracing & eBPF
- [[2024-01-31]] [All my favorite tracing tools: eBPF, QEMU, Perfetto, new ones I built and more](https://thume.ca/2023/12/02/tracing-methods/)
- [[2025-10-17]] [A Tour of eBPF in the Linux Kernel: Observability, Security and Networking](https://www.lucavall.in/blog/a-tour-of-ebpf-in-the-linux-kernel-observability-security-and-networking)
- [[2024-08-07]] [Writing a system call tracer using eBPF](https://sh4dy.com/2024/08/03/beetracer/)
- [[PagedOut_002_beta2.pdf#page=31|Tracing Recipes!]] – Mariusz Zaborski · [[Paged Out 02]]
- [[2026-07-09]] [Breaking eBPF Security: How Kernel Rootkits Blind Observability Tools](https://matheuzsecurity.github.io/hacking/ebpf-security-tools-hacking/)

### Logs
- [[2023-06-07]] [Parsing SSH Logs with Grafana Loki](https://voidquark.com/parsing-ssh-logs-with-grafana-loki/)
- [[2024-10-06]] [Cloud Logging Tips and Tricks](https://www.wiz.io/blog/cloud-logging-tips-and-tricks)
- [[2024-06-26]] [Dude, Where’s My Audit Logs?](https://ericonidentity.com/2023/08/29/dude-wheres-my-audit-logs/)

### Performance thinking
- [[PagedOut_008.pdf#page=57|Stop Guessing Worker Counts]] – Ziad Hassan · [[Paged Out 08]]
- [[2021-05-01]] [Infographics: Operation Costs in CPU Clock Cycles](http://ithare.com/infographics-operation-costs-in-cpu-clock-cycles/)
- [[PagedOut_002_beta2.pdf#page=33|Python Server Profiling: A quick guide (with real data)]] – Shay Nehmad · [[Paged Out 02]]
- [[PagedOut_005.pdf#page=28|Analyzing and Improving Performance Issues with Go applications]] – xnacly · [[Paged Out 05]]
- [[PagedOut_008.pdf#page=52|Integer comparison is not deterministic]] – John Nikolaides · [[Paged Out 08]]
- [[PagedOut_008.pdf#page=59|The Case of the Missing Megabytes]] – Shaun Pedicini · [[Paged Out 08]]
- [[2022-08-07]] [speedbump - TCP proxy with variable latency](https://github.com/kffl/speedbump)
- [[2026-09-13]] [Testing race conditions with memory access tracing and stack-based delay injection](https://projectzero.google/2026/09/maccconc-race-condition.html)

### Debugging
- [[2021-03-15]] [The Debugging Book](https://www.debuggingbook.org/)
- [[2021-08-01]] [The Best Debugging Story I’ve Ever Heard](https://patrickthomson.tumblr.com/post/2499755681/the-best-debugging-story-ive-ever-heard)
- [[2020-10-31]] [How Debuggers Work: Getting and Setting x86 Registers, Part 1](https://www.moritz.systems/blog/how-debuggers-work-getting-and-setting-x86-registers-part-1/)
- [[2022-04-13]] [What is a Breakpoint - Debugging Explained](https://www.youtube.com/watch?v=PVnjYgoX_ck)
- [[PagedOut_004_beta1.pdf#page=44|Headless GDB Scripting]] – Calle "ZetaTwo" Svensson · [[Paged Out 04]]
- [[PagedOut_003_beta1.pdf#page=31|RPI4 remote debug recipe!]] – Kajetan Brzuszczak · [[Paged Out 03]]
- [[2020-11-12]] [Linux Kernel Exploitation 0x0 Debugging the Kernel with QEMU](https://blog.k3170makan.com/2020/11/linux-kernel-exploitation-0x0-debugging.html)
- [[2023-12-24]] [Live Debugging Techniques for the Linux Kernel, Part 1 of 3](https://blogs.oracle.com/linux/post/live-kernel-debugging-1)
- [[2024-01-01]] [Patching, Instrumenting & Debugging Linux Kernel Modules](https://sam4k.com/patching-instrumenting-debugging-linux-kernel-modules/)
- [[2022-10-01]] [/dev/kmem + GDB Stub = kmemd](https://wkz.github.io/post/kmemd/)

### Fun
- [[2025-12-08]] [Grafana Dashboard for my Blackstone Smoker](https://paulsec.github.io/posts/grafana-dashboard-for-my-blackstone-smoker/)

## My notes
- 
