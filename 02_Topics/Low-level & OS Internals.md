---
type: topic
updated: 2026-12-26
---

# Low-level & OS Internals

## Overview
Assembly, CPU details and operating-system internals: x86 instruction encoding, page faults, syscalls, allocators, Windows/macOS/Linux internals.

**34 Paged Out! articles** across 9 issues (#1: 3, #2: 5, #4: 1, #5: 3, #6: 4, #7: 1, #8: 3, #9: 2, #10: 12).

## Key ideas
- *(Fill in as you read articles, or ask Claude to synthesize from specific articles.)*

## Open questions
- 

## Sources
### [[Paged Out 01]]
- [[PagedOut_001_beta1.pdf#page=6|Multi-bitness x86 code]] – Tomasz Grysztar *(Assembly)*
- [[PagedOut_001_beta1.pdf#page=7|AVR debug env for CTF and profit? Nah]] – Cesare Pizzi *(Assembly)*
- [[PagedOut_001_beta1.pdf#page=18|Windows Syscall Quiz]] – Mateusz Jurczyk *(OS Internals)*

### [[Paged Out 02]]
- [[PagedOut_002_beta2.pdf#page=7|The anatomy of x86 instruction]] – Tomasz Grysztar *(Assembly)*
- [[PagedOut_002_beta2.pdf#page=8|C as a portable assembly - Porting 32-bit assembly code to 64-bit]] – Michael Maltsev *(Assembly)*
- [[PagedOut_002_beta2.pdf#page=9|Baking really good x86/x64 shellcode for Windows]] – hh86 *(Assembly)*
- [[PagedOut_002_beta2.pdf#page=13|Faking kernel pointers as user pointers]] – tammela *(OS Internals)*
- [[PagedOut_002_beta2.pdf#page=14|How Much Has *NIX Changed?]] – Sean S Haas *(OS Internals)*

### [[Paged Out 04]]
- [[PagedOut_004_beta1.pdf#page=6|Python runs shellcode]] – Gynvael Coldwind, Łukasz Olejnik *(Assembly)*

### [[Paged Out 05]]
- [[PagedOut_005.pdf#page=22|Lord of the Apples: One Page To Rule Them All]] – Karol Mazurek *(OS Internals)*
- [[PagedOut_005.pdf#page=25|macOS Notifications Forensics]] – Csaba Fitzl *(OS Internals)*
- [[PagedOut_005.pdf#page=27|Make Your Own Linux with Buildroot and QEMU]] – Karol Przybylski *(OS Internals)*

### [[Paged Out 06]]
- [[PagedOut_006.pdf#page=15|Dodge This Pagefault: Trading #PF or EPT/#VE for a Benign #DB]] – Taylor Sessantini *(Assembly)*
- [[PagedOut_006.pdf#page=44|CVE-2024-40783 - Bypass macOS Time Machine’s TCC protection]] – Csaba Fitzl *(OS Internals)*
- [[PagedOut_006.pdf#page=45|Magic Buddy Allocation]] – Matthew Sotoudeh *(OS Internals)*
- [[PagedOut_006.pdf#page=46|Restoring missing privileges of service accounts]] – Mateusz "Nism0" Haba *(OS Internals)*

### [[Paged Out 07]]
- [[PagedOut_007.pdf#page=33|Globally Shared: injecting your data everywhere at once]] – Taylor Sessantini *(OS Internals)*

### [[Paged Out 08]]
- [[PagedOut_008.pdf#page=22|The x86 Read Watchpoint That Doesn’t Exist]] – Xusheng Li *(Assembly)*
- [[PagedOut_008.pdf#page=42|Spoofing arbitrary commandlines on Windows]] – Jonathan Bar Or *(OS Internals)*
- [[PagedOut_008.pdf#page=43|Linux terminal emulator architecture]] – Gynvael Coldwind *(OS Internals)*

### [[Paged Out 09]]
- [[PagedOut_009.pdf#page=40|Empty capabilities (not really)]] – Enrique Soriano-Salvador *(OS Internals)*
- [[PagedOut_009.pdf#page=41|An Unexpected Computer]] – Nicolas Seriot *(OS Internals)*

### [[Paged Out 10]]
- [[PagedOut_010.pdf#page=10|8kto: Synthesizing Constants in an 8-bit Fixed-Width ISA]] – wh0crypt *(Assembly)*
- [[PagedOut_010.pdf#page=11|A JIT Compiler in 30 Lines of C]] – Dr. Sapna V M, Prajwal Chowdary M, Prasad Honnavalli *(Assembly)*
- [[PagedOut_010.pdf#page=12|Epson HX-20 Assembly Programming]] – Kjetil Erga *(Assembly)*
- [[PagedOut_010.pdf#page=13|Optimizing a RISC-V Decoder]] – Zeyi Xu *(Assembly)*
- [[PagedOut_010.pdf#page=14|the world’s slowest assembly instruction]] – xoreaxeaxeax *(Assembly)*
- [[PagedOut_010.pdf#page=15|x86->RISC-V Cheat Sheet]] – J. 'akses' Burger *(Assembly)*
- [[PagedOut_010.pdf#page=36|DLL Injection into Protected Procs]] – Levi Cailleret *(OS Internals)*
- [[PagedOut_010.pdf#page=37|Evading the ETW Threat Intelligence APC Sensor]] – Upayan *(OS Internals)*
- [[PagedOut_010.pdf#page=38|VLC as root and the magic sed]] – Enrique Soriano-Salvador *(OS Internals)*
- [[PagedOut_010.pdf#page=40|Windows Namespaces: Lost Story]] – pwn2nice *(OS Internals)*
- [[PagedOut_010.pdf#page=41|Windows Sockets: Good, Bad, Very Ugly]] – pwn2nice *(OS Internals)*
- [[PagedOut_010.pdf#page=43|418 - I'm a Teafault]] – Artur Augustyniak *(OS Internals)*

