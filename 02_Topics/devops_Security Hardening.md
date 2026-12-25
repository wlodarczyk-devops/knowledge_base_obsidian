---
type: topic
tags: [devops]
updated: 2026-12-26
---

# devops_Security Hardening

Part of [[devops_Start Here]].

## Overview
Defending the servers you run: Linux hardening, SSH (more interesting than it looks), secrets management, sandboxing, disk encryption and boot security, honeypots and detection engineering.

## ⭐ Start with these
- [[PagedOut_005.pdf#page=58|Hackers' Favorite SSH Usernames: A Top 320 Ranking]] – Szymon Morawski · [[Paged Out 05]] — *the 320 usernames bots actually try against SSH*
- [[2022-06-08]] [Creating a backdoor in PAM in 5 line of code](https://0x90909090.blogspot.com/2016/06/creating-backdoor-in-pam-in-5-line-of.html) — *a working PAM backdoor in 5 lines of code: a reason to watch /etc/pam.d*
- [[2023-12-28]] [SSH ProxyCommand == unexpected code execution (CVE-2023-51385)](https://vin01.github.io/piptagole/ssh/security/openssh/libssh/remote-code-execution/2023/12/20/openssh-proxycommand-libssh-rce.html) — *SSH ProxyCommand as an unexpected code-execution path*
- [[2025-01-06]] [The Day We Unveiled the Secret Rotation Illusion](https://www.clutch.security/blog/the-day-we-unveiled-the-secret-rotation-illusion) — *'The day we unveiled the secret rotation illusion'*
- [[PagedOut_009.pdf#page=86|When the host stops mattering: Offensive security in immutable systems]] – Fred Peña Urbina · [[Paged Out 09]] — *attacking immutable OSes (Talos etc.), where persistence doesn't work*

## Sources
### Linux server hardening
- [[2023-09-11]] [How To Secure A Linux Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server)
- [[2023-11-06]] [Linux Hardening Guide](https://madaidans-insecurities.github.io/guides/linux-hardening.html)
- [[2020-07-09]] [Hardened Debian GNU/Linux and CentOS 8 distro auditing](https://github.com/hardenedlinux/harbian-audit)
- [[2021-01-14]] [Kconfig hardening tests](https://blog.herecura.eu/blog/2020-05-30-kconfig-hardening-tests/)
- [[2021-08-16]] [Linux Kernel Defence Map](https://github.com/a13xp0p0v/linux-kernel-defence-map)
- [[2024-07-22]] [Compiler Options Hardening Guide for C and C++](https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html)
- [[2026-02-20]] [Clang Hardening Cheat Sheet - Ten Years Later](https://blog.quarkslab.com/clang-hardening-cheat-sheet-ten-years-later.html)
- [[PagedOut_001_beta1.pdf#page=65|What to pack for a deserted Linux Island?]] – Shay Nehmad · [[Paged Out 01]]

### SSH
- [[2020-06-22]] [Cryptography of SSH](https://mnin.org/write/2006_sshcrypto.html)
- [[2023-07-15]] [SSH Key Compromise Risks and Countermeasures](https://sandflysecurity.com/blog/ssh-key-compromise-risks-and-countermeasures/)
- [[PagedOut_008.pdf#page=90|Securing SSH keys: ssh-tpm-agent]] – Morten Linderud · [[Paged Out 08]]
- [[PagedOut_002_beta2.pdf#page=22|Easy TOTP 2fa for SSH bash shells]] – Garcia-Jimenez, Santiago · [[Paged Out 02]]
- [[PagedOut_005.pdf#page=58|Hackers' Favorite SSH Usernames: A Top 320 Ranking]] – Szymon Morawski · [[Paged Out 05]]
- [[PagedOut_005.pdf#page=53|Circumventing Disabled SSH Port-Forwarding with a Multiplexer]] – Guy Sviry · [[Paged Out 05]]
- [[2023-12-14]] [Examining OpenSSH Sandboxing and Privilege Separation – Attack Surface Analysis](https://jfrog.com/blog/examining-openssh-sandboxing-and-privilege-separation-attack-surface-analysis/)
- [[2023-10-15]] [Zero Effort Private Key Compromise: Abusing SSH-Agent For Lateral Movement](https://grahamhelton.com/blog/ssh_agent/)
- [[2023-12-28]] [SSH ProxyCommand == unexpected code execution (CVE-2023-51385)](https://vin01.github.io/piptagole/ssh/security/openssh/libssh/remote-code-execution/2023/12/20/openssh-proxycommand-libssh-rce.html)
- [[2025-10-11]] [Bash a newline: Exploiting SSH via ProxyCommand, again (CVE-2025-61984)](https://dgl.cx/2025/10/bash-a-newline-ssh-proxycommand-cve-2025-61984)
- [[2023-12-16]] [Leveraging ssh-keygen for Arbitrary Execution (and Privilege Escalation)](https://seanpesce.blogspot.com/2023/03/leveraging-ssh-keygen-for-arbitrary.html)
- [[2024-09-12]] [SSH Keystroke Obfuscation Bypass](https://crzphil.github.io/posts/ssh-obfuscation-bypass/)
- [[2022-12-16]] [Sniffing SSH Passwords](https://networklogician.com/2021/04/17/sniffing-ssh-passwords/)
- [[2020-11-10]] [Yantra Manav – A wormable SSH bot](https://akijosberryblog.wordpress.com/2020/11/08/yantra-manav-a-wormable-ssh-bot/)
- [[2026-02-14]] [Journeys in Hosting 1/x - Precomputed SSH Host Keys](https://dataplane.org/jtk/blog/2025/09/hosting-stories-1/)

### Privilege, PAM, sudo & SELinux
- [[2022-03-04]] [Writing Your Own Sudo](https://rtpg.co/2022/02/13/your-own-sudo.html)
- [[2022-06-08]] [Creating a backdoor in PAM in 5 line of code](https://0x90909090.blogspot.com/2016/06/creating-backdoor-in-pam-in-5-line-of.html)
- [[2023-06-28]] [Bypassing SELinux with init_module](https://seanpesce.blogspot.com/2023/05/bypassing-selinux-with-initmodule.html)
- [[2024-11-21]] [SELinux bypasses](https://klecko.github.io/posts/selinux-bypasses/)
- [[2023-07-29]] [My Methods To Achieve Persistence In Linux Systems](https://flaviu.io/advanced-persistent-threat/)
- [[2024-08-25]] [Commonly Abused Linux Initial Access Techniques and Detection Strategies](https://www.magonia.io/blog/commonly-abused-linux-access-detection-strategies)
- [[2026-07-07]] [Fantastic clear-text passwords and where to collect them (Part 1 - Linux)](https://dfir.ch/posts/fantastic_passwords_linux/)

### Secrets
- [[2022-06-18]] [Awesome list of secrets in environment variables](https://github.com/Puliczek/awesome-list-of-secrets-in-environment-variables)
- [[2025-01-06]] [The Day We Unveiled the Secret Rotation Illusion](https://www.clutch.security/blog/the-day-we-unveiled-the-secret-rotation-illusion)
- [[2024-01-31]] [Methodology: How we discovered over 18,000 API secret tokens](https://escape.tech/blog/how-we-discovered-over-18-000-api-secret-tokens/)
- [[2023-03-24]] [Introducing Badsecrets](https://blog.blacklanternsecurity.com/p/introducing-badsecrets)
- [[2021-09-09]] [Static Token And Credential Scanner](https://github.com/stacscan/stacs)
- [[PagedOut_003_beta1.pdf#page=32|Idea behind Khazad-dûm – a TPM2 secret manager!]] – Mateusz Lewczak · [[Paged Out 03]]

### Sandboxing & isolation
- [[2024-08-31]] [GNU/Linux Sandboxing - A Brief Review](https://hardenedlinux.org/blog/2024-08-20-gnu/linux-sandboxing-a-brief-review/)
- [[2026-10-03]] [Is sandboxing sufficient to contain rogue agents?](https://blog.cryptographyengineering.com/2026/09/30/is-sandboxing-sufficient-to-contain-rogue-agents/)
- [[PagedOut_009.pdf#page=89|sandboxec: Practical command sandboxing for AI agents]] – Dwi (dw1) Siswanto · [[Paged Out 09]]
- [[PagedOut_009.pdf#page=86|When the host stops mattering: Offensive security in immutable systems]] – Fred Peña Urbina · [[Paged Out 09]]

### Disk encryption, TPM & boot
- [[PagedOut_007.pdf#page=63|How to encrypt your device, like a boss]] – Idan Kor · [[Paged Out 07]]
- [[2023-10-17]] [Vulnerabilities in the TPM 2.0 reference implementation code](https://blog.quarkslab.com/vulnerabilities-in-the-tpm-20-reference-implementation-code.html)
- [[2024-02-28]] [TPMs Hate Him! (Some Weird Tricks To Break FDE and Bypass Attestation)](https://hacky.solutions/blog/2024/02/tpm-attack)
- [[2024-12-01]] [GRUB LUKS Bypass and Dump](https://remyhax.xyz/posts/luks-vm-dump/)
- [[2024-12-03]] [Bootkitty: Analyzing the first UEFI bootkit for Linux](https://www.welivesecurity.com/en/eset-research/bootkitty-analyzing-first-uefi-bootkit-linux/)
- [[PagedOut_008.pdf#page=88|Stack Clashing the GRUB2 Bootloader]] – bah · [[Paged Out 08]]
- [[PagedOut_010.pdf#page=67|Bypassing UEFI/BIOS password enforcement via BootNext]] – Beatriz Fresno Naumova · [[Paged Out 10]] — *WinRE's "Use a device" writes BootNext, skipping the firmware admin-password check*

### Detection, honeypots & labs
- [[2023-12-06]] [ved-ebpf: Kernel Exploit and Rootkit Detection using eBPF](https://securityonline.info/ved-ebpf-kernel-exploit-and-rootkit-detection-using-ebpf/)
- [[2024-11-15]] [EDR Internals for macOS and Linux](https://www.outflank.nl/blog/2024/06/03/edr-internals-macos-linux/)
- [[2026-07-09]] [Breaking eBPF Security: How Kernel Rootkits Blind Observability Tools](https://matheuzsecurity.github.io/hacking/ebpf-security-tools-hacking/)
- [[2022-08-21]] [Introducing Threatest, a Go framework for end-to-end testing of threat detection rules](https://securitylabs.datadoghq.com/articles/threatest-end-to-end-testing-threat-detection/)
- [[2026-12-05]] [Becoming a Detection Engineer, Part 3: Detections as Code](https://enleak.dev/writing/detections-as-code)
- [[2023-01-14]] [Detection Engineering Maturity Matrix](https://detectionengineering.io/)
- [[2021-04-17]] [honey_pot T-Pot - The All In One Honeypot Platform bee](https://github.com/telekom-security/tpotce)
- [[PagedOut_005.pdf#page=56|EasyHoneypot]] – Garcia-Jimenez, Santiago · [[Paged Out 05]]
- [[2020-11-05]] [The Art of the Honeypot Account: Making the Unusual Look Normal](https://www.hub.trimarcsecurity.com/post/the-art-of-the-honeypot-account-making-the-unusual-look-normal)
- [[PagedOut_004_beta1.pdf#page=48|Building a portable blue team home lab]] – Marko Andrejić · [[Paged Out 04]]
- [[2023-01-04]] [What Is Zero Trust, And Why It’s Old New](https://itnext.io/what-is-zero-trust-and-why-its-old-news-deed1cb1a2d7)
- [[PagedOut_010.pdf#page=73|Syscall Sidequest: TCP Fast Open]] – 4n4s4zi · [[Paged Out 10]] — *a blind spot in eBPF/syscall-based monitors (Falco, Tetragon, Tracee)*
- [[PagedOut_010.pdf#page=70|KQL When bin() is Not Enough]] – Jędrzej Kowalski · [[Paged Out 10]] — *fixed time bins miss bursts that cross a boundary; use sliding windows*

### Big picture
- [[2025-06-01]] [The Path to Memory Safety is Inevitable](https://hardenedlinux.org/blog/2025-05-07-the-path-to-memory-safety-is-inevitable/)

## My notes
- 
