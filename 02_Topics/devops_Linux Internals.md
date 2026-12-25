---
type: topic
tags: [devops]
updated: 2026-12-26
---

# devops_Linux Internals

Part of [[devops_Start Here]].

## Overview
How Linux really works under the hood: processes, memory, syscalls, ELF binaries, eBPF/io_uring, capabilities, boot. Includes a handful of famous kernel bugs, because their write-ups are some of the best internals tutorials around.

## ⭐ Start with these
- [[2021-05-22]] [Linux Internals: How /proc/self/mem writes to unwritable memory](https://offlinemark.com/2021/05/12/an-obscure-quirk-of-proc/) — *how a process can write to memory marked read-only, via /proc/self/mem*
- [[PagedOut_008.pdf#page=89|What's the deal with "1" in ptrace(PTRACE_TRACEME, 0, 1, NULL)?]] – dynaspinner64 · [[Paged Out 08]] — *a one-page mystery about a magic argument everyone copies*
- [[2024-11-11]] [Hiding Linux Processes with Bind Mounts](https://righteousit.com/2024/07/24/hiding-linux-processes-with-bind-mounts/) — *hide a process from ps/top with nothing but a bind mount*
- [[2022-03-14]] [Linux containers in 500 lines of code](https://blog.lizzie.io/linux-containers-in-500-loc.html) — *build containers yourself to see they're just namespaces + cgroups*
- [[2023-11-26]] [SRE deep dive into Linux Page Cache](https://biriukov.dev/docs/page-cache/0-linux-page-cache-for-sre/) — *the page cache explained for SREs: why 'free' memory isn't what you think*

## Sources
### Processes & syscalls
- [[2020-11-07]] [Life and Death of a Linux Process](https://natanyellin.com/posts/life-and-death-of-a-linux-process/)
- [[2023-11-16]] [How does Linux start a process](https://iq.thc.org/how-does-linux-start-a-process)
- [[PagedOut_001_beta1.pdf#page=52|Fun with process descriptors]] – Mariusz "oshogbo" Zaborski · [[Paged Out 01]]
- [[PagedOut_002_beta2.pdf#page=37|execs: the missing exec functions in the standard C library]] – Renzo (rd235) Davoli/V² team · [[Paged Out 02]]
- [[2023-10-27]] [Linux kernel syscall tables](https://syscalls.mebeim.net/?table=x86/64/x64/v6.5)
- [[2026-02-06]] [Evolution of the x86 context switch in Linux](https://www.maizure.org/projects/evolution_x86_context_switch_linux/)
- [[2020-09-26]] [An introduction to Linux kernel initcalls](https://www.collabora.com/news-and-blog/blog/2020/07/14/introduction-to-linux-kernel-initcalls/)
- [[PagedOut_001_beta1.pdf#page=27|Introduction to ptrace - injecting code into a running process]] – Karol Trociński · [[Paged Out 01]]
- [[2023-11-30]] [Linux ptrace introduction AKA injecting into sshd for fun](https://blog.xpnsec.com/linux-process-injection-aka-injecting-into-sshd-for-fun/)
- [[PagedOut_008.pdf#page=89|What's the deal with "1" in ptrace(PTRACE_TRACEME, 0, 1, NULL)?]] – dynaspinner64 · [[Paged Out 08]]
- [[2025-03-09]] [The Definitive Guide to Linux Process Injection](https://www.akamai.com/blog/security-research/the-definitive-guide-to-linux-process-injection)
- [[2024-11-11]] [Hiding Linux Processes with Bind Mounts](https://righteousit.com/2024/07/24/hiding-linux-processes-with-bind-mounts/)

### Memory
- [[2022-03-28]] [Linternals: Virtual Memory0x02](https://sam4k.com/linternals-virtual-memory-0x02/)
- [[2024-10-26]] [Memory Management - Part 1: Virtual memory and Paging concepts](https://blog.reodus.com/posts/memory-management-part1/)
- [[2025-10-09]] [Fundamental of Virtual Memory](https://nghiant3223.github.io/2025/05/29/fundamental_of_virtual_memory.html)
- [[2024-01-19]] [Linternals: Introducing Memory Allocators & The Page Allocator](https://sam4k.com/linternals-memory-allocators-part-1/)
- [[2025-06-11]] [A Quick Dive Into The Linux Kernel Page Allocator](https://syst3mfailure.io/linux-page-allocator/)
- [[2023-11-30]] [Linux SLUB Allocator Internals and Debugging, Part 1 of 4](https://blogs.oracle.com/linux/post/linux-slub-allocator-internals-and-debugging-1)
- [[2024-02-12]] [Exploring Linux's New Random Kmalloc Cache](https://sam4k.com/exploring-linux-random-kmalloc-caches/)
- [[2024-12-11]] [Pinning User-space Pages in the Linux Kernel: Exploring get_user_pages, pin_user_pages, and Page Table Walking](https://blogs.oracle.com/linux/post/pinning-userspace-pages-in-the-linux-kernel)
- [[2021-05-22]] [Linux Internals: How /proc/self/mem writes to unwritable memory](https://offlinemark.com/2021/05/12/an-obscure-quirk-of-proc/)
- [[2023-11-26]] [SRE deep dive into Linux Page Cache](https://biriukov.dev/docs/page-cache/0-linux-page-cache-for-sre/)
- [[PagedOut_003_beta1.pdf#page=30|The Quest of malloc(0)]] – Cesare Pizzi · [[Paged Out 03]]
- [[PagedOut_002_beta2.pdf#page=41|What If - We tried to malloc infinitely?]] – Poda · [[Paged Out 02]]
- [[PagedOut_002_beta2.pdf#page=21|Super Simple but Efficient C Allocator]] – Agoston Szepessy · [[Paged Out 02]]
- [[2025-01-26]] [Everything About Memory Allocators: Write A Simple Memory Allocator](https://mohitmishra786.github.io/chessman/2024/11/24/Everything-About-Memory-Allocators-Write-a-simple-memory-allocator.html)
- [[PagedOut_010.pdf#page=43|418 - I'm a Teafault]] – Artur Augustyniak · [[Paged Out 10]] — *resolving page faults in userspace (userfaultfd) by fetching pages over HTTP*

### eBPF & io_uring
- [[2020-11-27]] [How io_uring and eBPF Will Revolutionize Programming in Linux](https://www.scylladb.com/2020/05/05/how-io_uring-and-ebpf-will-revolutionize-programming-in-linux/)
- [[2025-10-17]] [A Tour of eBPF in the Linux Kernel: Observability, Security and Networking](https://www.lucavall.in/blog/a-tour-of-ebpf-in-the-linux-kernel-observability-security-and-networking)
- [[2024-08-07]] [Writing a system call tracer using eBPF](https://sh4dy.com/2024/08/03/beetracer/)
- [[PagedOut_003_beta1.pdf#page=34|Adding a custom syscall without modifying the Linux kernel – eBPF]] – Artur Jamro · [[Paged Out 03]]
- [[2024-06-20]] [io_uring subsystem - Part 1](https://sh4dy.com/2024/04/03/io_uring_1/)
- [[2022-02-20]] [Microsoft Brings eBPF to Windows](https://thenewstack.io/microsoft-brings-ebpf-to-windows/)

### ELF, linking & execution tricks
- [[2021-02-19]] [Introduction to the ELF Format: The ELF Header Part I](https://blog.k3170makan.com/2018/09/introduction-to-elf-format-elf-header.html)
- [[2021-03-29]] [1 Handmade Linux x86 executables: ELF header](https://www.youtube.com/watch?v=XH6jDiKxod8)
- [[2020-12-01]] [Emulating linux/AMD64 userland: interpreting an ELF binary](https://notes.eatonphil.com/emulating-amd64-starting-with-elf.html)
- [[2023-04-13]] [n-Memory-Only ELF Execution (Without tmpfs)](https://magisterquis.github.io/2018/03/31/in-memory-only-elf-execution.html)
- [[2026-09-23]] [Fileless ELF Execution via O_TMPFILE](https://matheuzsecurity.github.io/hacking/fileless-loader-bypassing-elastic-memfd/)
- [[2026-09-15]] [Fileless ELF Execution via Kernel Keyring](https://matheuzsecurity.github.io/hacking/linux-kernel-keyring-fileless-exec/)
- [[PagedOut_008.pdf#page=79|ELF-in-a-Python: In-Memory Loader with memfd + execveat]] – Kil3r of Lam3rZ · [[Paged Out 08]]
- [[PagedOut_005.pdf#page=57|Execve(2)-less dropper to annoy security engineers]] – Hugo Blanc · [[Paged Out 05]]
- [[2023-09-03]] [Executing Arbitrary Code & Executables in Read-Only FileSystems](https://labs.withsecure.com/publications/executing-arbitrary-code-executables-in-read-only-filesystems)
- [[2024-01-27]] [Bypassing a noexec by elf roping](https://blog.xilokar.info/bypassing-a-noexec-by-elf-roping.html)
- [[2023-08-26]] [Linux rootkits explained – Part 1: Dynamic linker hijacking](https://www.wiz.io/blog/linux-rootkits-explained-part-1-dynamic-linker-hijacking)
- [[PagedOut_005.pdf#page=60|How to generate a Linux static build of a binary]] – Daniele "Mte90" Scasciafratte · [[Paged Out 05]]

### Permissions & capabilities
- [[PagedOut_002_beta2.pdf#page=62|Deprecating set-uid - Capability DO]] – D/V²team · [[Paged Out 02]]
- [[PagedOut_009.pdf#page=40|Empty capabilities (not really)]] – Enrique Soriano-Salvador · [[Paged Out 09]]
- [[2025-07-01]] [The Journey of Bypassing Ubuntu’s Unprivileged Namespace Restriction](https://u1f383.github.io/linux/2025/06/26/the-journey-of-bypassing-ubuntus-unprivileged-namespace-restriction.html)
- [[PagedOut_010.pdf#page=38|VLC as root and the magic sed]] – Enrique Soriano-Salvador · [[Paged Out 10]] — *VLC refuses to run as root; `sed s/geteuid/getppid/` on the ELF binary fixes it, and the article explains why*

### Build your own Linux / kernel
- [[2020-12-03]] [Busybox-based Linux distro from scratch](https://re-ws.pl/2020/11/busybox-based-linux-distro-from-scratch/)
- [[PagedOut_005.pdf#page=27|Make Your Own Linux with Buildroot and QEMU]] – Karol Przybylski · [[Paged Out 05]]
- [[2021-04-28]] [Fast init for Linux systems. Cookies included](https://github.com/troglobit/finit/)
- [[2021-08-12]] [A Tiny Linux-Compatible Kernel](https://github.com/vvaltchev/tilck)
- [[2021-08-12]] [The Linux Kernel Module Programming Guide](https://sysprog21.github.io/lkmpg/)
- [[2024-07-26]] [Exploring GNU extensions in the Linux kernel](https://maskray.me/blog/2024-05-12-exploring-gnu-extensions-in-linux-kernel)
- [[2020-12-07]] [The future of 32-bit Linux](https://lwn.net/SubscriberLink/838807/9b293f03c03ef0c5/)

### Everyday admin knowledge
- [[2021-06-07]] [Understanding Linux Cron Jobs](https://www.secjuice.com/linux-basics-cron-jobs/)
- [[2023-03-01]] [How to List Files Installed From a RPM or DEB Package in Linux](https://www.tecmint.com/list-files-installed-from-rpm-deb-package-in-linux/)
- [[2024-10-02]] [What are random numbers and how they are managed on Linux?](https://sergioprado.blog/what-are-random-numbers-and-how-they-are-managed-on-linux/)
- [[PagedOut_001_beta1.pdf#page=65|What to pack for a deserted Linux Island?]] – Shay Nehmad · [[Paged Out 01]]
- [[PagedOut_002_beta2.pdf#page=14|How Much Has *NIX Changed?]] – Sean S Haas · [[Paged Out 02]]

### Famous bugs that teach internals
- [[2022-05-11]] [Learning Linux kernel exploitation - Part 2 - CVE-2022-0847](https://0x434b.dev/learning-linux-kernel-exploitation-part-2-cve-2022-0847/)
- [[2025-06-13]] [The Evolution of Dirty COW (1)](https://u1f383.github.io/linux/2025/03/27/the-evolution-of-COW-1.html)
- [[2023-12-24]] [Exploit & Debug Looney Tunables CVE-2023-4911 Local Privilege Escalation in the glibc's ld.so](https://flex0geek.blogspot.com/2023/11/exploit-debug-looney-tunables-cve-2023.html)
- [[2021-06-15]] [Privilege escalation with polkit: How to get root on Linux with a seven-year-old bug](https://github.blog/2021-06-10-privilege-escalation-polkit-root-on-linux-with-bug/)
- [[2021-08-16]] [Sequoia: A Local Privilege Escalation Vulnerability in Linux’s Filesystem Layer CVE-2021-339099](https://blog.qualys.com/vulnerabilities-threat-research/2021/07/20/sequoia-a-local-privilege-escalation-vulnerability-in-linuxs-filesystem-layer-cve-2021-33909)
- [[2022-03-06]] [New Linux Vulnerability CVE-2022-0492 Affecting Cgroups: Can Containers Escape?](https://unit42.paloaltonetworks.com/cve-2022-0492-cgroups/)
- [[2021-08-16]] [Linux Kernel Defence Map](https://github.com/a13xp0p0v/linux-kernel-defence-map)

### Just for fun
- [[PagedOut_009.pdf#page=45|Linux in a Pixel Shader]] – pi · [[Paged Out 09]]
- [[2024-11-25]] [WebVM 2.0: A complete Linux Desktop Environment in the browser via WebAssembly](https://labs.leaningtech.com/blog/webvm-20)

## My notes
- 
