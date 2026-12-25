---
type: source
source_type: magazine
series: Paged Out!
issue: 10
released: "2026-12"
url: https://pagedout.institute/
file: "[[PagedOut_010.pdf]]"
author: Various (ed. Gynvael Coldwind / Paged Out! Institute)
date_added: 2026-12-26
topics:
  - "[[Artificial Intelligence]]"
  - "[[Cryptography]]"
  - "[[Hardware & Electronics]]"
  - "[[Low-level & OS Internals]]"
  - "[[Networks & SysAdmin]]"
  - "[[Programming]]"
  - "[[Retro & Demoscene]]"
  - "[[Reverse Engineering]]"
  - "[[Security & Hacking]]"
  - "[[Tech Culture & History]]"
---

# Paged Out! #10

Part of [[Paged Out!]] · PDF: [[PagedOut_010.pdf]] · 64 articles

## Summary
The December 2026 issue. The whole editorial is about a new AI policy: from #11 on, the first submitted draft of an article must be 100% human-written (AI may only polish it after approval), and authors must agree to AI-detector and watermark checks. Security is the largest section: a UEFI password bypass via BootNext, TCP Fast Open as a way around syscall-based monitoring (Falco, AppArmor/SELinux), KQL sliding windows for threat hunting, replaying a home-alarm packet and rescuing a dead POS system with QEMU. Assembly and OS internals are big too (a JIT in 30 lines of C, the world's slowest x86 instruction, an x86->RISC-V cheat sheet, DLL injection into protected processes, ETW evasion, userspace page faults served over HTTP). The issue also has a large Art section, retro pieces (Lua on the Game Boy Advance, Uridium) and Gynvael testing 64 cheap LLMs on the Human Shader challenge.

> [!note] How this summary was made
> Based on the editorial and the full article index. Individual articles are not summarized yet: ask Claude to *"summarize the X article from Paged Out 10"* for a deep dive.

## Highlights
- [[PagedOut_010.pdf#page=73|Syscall Sidequest: TCP Fast Open]] – 4n4s4zi
- [[PagedOut_010.pdf#page=67|Bypassing UEFI/BIOS password enforcement via BootNext]] – Beatriz Fresno Naumova
- [[PagedOut_010.pdf#page=14|the world’s slowest assembly instruction]] – xoreaxeaxeax
- [[PagedOut_010.pdf#page=34|I forced cheap LLMs to do the Human Shader challenge]] – Gynvael Coldwind
- [[PagedOut_010.pdf#page=78|The Deletion Circuit-Breaker]] – Loreweavr

## Article index
Click a title to open the PDF at that page.

### Algorithms → [[Programming]]
- [[PagedOut_010.pdf#page=6|Image compression using Singular Value Decomposition]] – Tomáš Roun
- [[PagedOut_010.pdf#page=8|Under the microscope: Monopoly (Sega Genesis)]] – Bo Bayles

### Artificial Intelligence
- [[PagedOut_010.pdf#page=34|I forced cheap LLMs to do the Human Shader challenge]] – Gynvael Coldwind

### Assembly → [[Low-level & OS Internals]]
- [[PagedOut_010.pdf#page=10|8kto: Synthesizing Constants in an 8-bit Fixed-Width ISA]] – wh0crypt
- [[PagedOut_010.pdf#page=11|A JIT Compiler in 30 Lines of C]] – Dr. Sapna V M, Prajwal Chowdary M, Prasad Honnavalli
- [[PagedOut_010.pdf#page=12|Epson HX-20 Assembly Programming]] – Kjetil Erga
- [[PagedOut_010.pdf#page=13|Optimizing a RISC-V Decoder]] – Zeyi Xu
- [[PagedOut_010.pdf#page=14|the world’s slowest assembly instruction]] – xoreaxeaxeax
- [[PagedOut_010.pdf#page=15|x86->RISC-V Cheat Sheet]] – J. 'akses' Burger

### Cryptography
- [[PagedOut_010.pdf#page=18|Breaking Bad: Real Curves over a Complex Torus]] – Mirko Nikic (@mirkhoff)
- [[PagedOut_010.pdf#page=19|Making manual encryption with a one-time pad less forgeable]] – Stephen Hewitt
- [[PagedOut_010.pdf#page=22|SHA-3 Explained]] – Vincent Cozzo

### Demoscene → [[Retro & Demoscene]]
- [[PagedOut_010.pdf#page=24|Squeezing a Rust + wgpu engine into a 494KB WASM binary]] – Michal Klos

### Food for Thought → [[Tech Culture & History]]
- [[PagedOut_010.pdf#page=26|Being There]] – Will Sinatra

### GameDev → [[Programming]]
- [[PagedOut_010.pdf#page=28|Hackceler8: Hacking console games for fun and profit]] – Erik Varga, Mateusz Lenik

### Hardware → [[Hardware & Electronics]]
- [[PagedOut_010.pdf#page=29|How Robots Work]] – Ben Katz
- [[PagedOut_010.pdf#page=31|Teaching a Trackball to Fly]] – Borys Kabakov
- [[PagedOut_010.pdf#page=32|The PS5-Based AMD APU Board BC-250 Runs ROCm Now]] – Artur Andrzejczak

### OS Internals → [[Low-level & OS Internals]]
- [[PagedOut_010.pdf#page=36|DLL Injection into Protected Procs]] – Levi Cailleret
- [[PagedOut_010.pdf#page=37|Evading the ETW Threat Intelligence APC Sensor]] – Upayan
- [[PagedOut_010.pdf#page=38|VLC as root and the magic sed]] – Enrique Soriano-Salvador
- [[PagedOut_010.pdf#page=40|Windows Namespaces: Lost Story]] – pwn2nice
- [[PagedOut_010.pdf#page=41|Windows Sockets: Good, Bad, Very Ugly]] – pwn2nice
- [[PagedOut_010.pdf#page=43|418 - I'm a Teafault]] – Artur Augustyniak

### Programming
- [[PagedOut_010.pdf#page=45|Bake Your Cake And Not Eat It]] – Irfan Ali
- [[PagedOut_010.pdf#page=46|Command Line Parsing as a Cross-Language Idiom]] – Jos'h Fuller
- [[PagedOut_010.pdf#page=48|Embedding Lua in Nim]] – Will Sinatra
- [[PagedOut_010.pdf#page=49|How fast does the vector grow?]] – Maciej Ficek
- [[PagedOut_010.pdf#page=50|Surviving porting old code to new API: a recipe]] – Kevin Ottens
- [[PagedOut_010.pdf#page=53|When you have to sort, sort. Otherwise shuffle.]] – Corentin Plouët
- [[PagedOut_010.pdf#page=54|Wrangling environment variables (as boot time dependencies)]] – Benjamin Wil

### Retro → [[Retro & Demoscene]]
- [[PagedOut_010.pdf#page=56|Develop a mini game with Lua 5.3 on a Game Boy Advance]] – Daniele "Mte90" Scasciafratte
- [[PagedOut_010.pdf#page=58|Eighteen sectors in a nine-sector track]] – Ange 'Corkami' Albertini
- [[PagedOut_010.pdf#page=59|Infinite $$$ Glitch in The Aethra Chronicles]] – Gynvael Coldwind
- [[PagedOut_010.pdf#page=60|URIDIUM/DREADNOUGHT/ASSEMBLY]] – Rob Hogan

### Reverse Engineering
- [[PagedOut_010.pdf#page=62|Impossible Disassembly: Breaking disassembles interpretation]] – Z3bra
- [[PagedOut_010.pdf#page=63|The DWARF Virtual Machine]] – Dr Sapna V M
- [[PagedOut_010.pdf#page=64|The Last 5% Problem of Rewriting Software with AI]] – Xusheng Li
- [[PagedOut_010.pdf#page=65|Vectorized S-Box for Obfuscation]] – Calle "ZetaTwo" Svensson

### Security/Hacking → [[Security & Hacking]]
- [[PagedOut_010.pdf#page=66|A tiny token puzzle]] – Anders Märak Leffler
- [[PagedOut_010.pdf#page=67|Bypassing UEFI/BIOS password enforcement via BootNext]] – Beatriz Fresno Naumova
- [[PagedOut_010.pdf#page=68|Disarming a Home Alarm With a Recorded Packet]] – z
- [[PagedOut_010.pdf#page=69|Hacking POS System for Fun and Profit (Migration)]] – sydiepus
- [[PagedOut_010.pdf#page=70|KQL When bin() is Not Enough]] – Jędrzej Kowalski
- [[PagedOut_010.pdf#page=71|MOLE - A Binary Ninja Plugin for Static Taint Analysis]] – Damian Pfammatter
- [[PagedOut_010.pdf#page=72|Printf is Turing-Complete]] – Dr. Sapna V M, Prajwal Chowdary M, Prasad Honnavalli
- [[PagedOut_010.pdf#page=73|Syscall Sidequest: TCP Fast Open]] – 4n4s4zi
- [[PagedOut_010.pdf#page=74|The Bug That Wasn’t a Vulnerability]] – Ted "Tedsig42" Kouhouenou, Melon "Leemoon42" Kouhouenou
- [[PagedOut_010.pdf#page=75|The Reality of Data Removal Services]] – Haris Qazi
- [[PagedOut_010.pdf#page=76|The role of symbolic execution in security (aka How to leverage math to rob a bank)]] – João Videira

### SysAdmin → [[Networks & SysAdmin]]
- [[PagedOut_010.pdf#page=78|The Deletion Circuit-Breaker]] – Loreweavr

### Art
- [[PagedOut_010.pdf#page=9|A silent gaze]] – Vasyl
- [[PagedOut_010.pdf#page=16|Arachnoid Matter]] – Stan Ragets
- [[PagedOut_010.pdf#page=20|Cold City]] – Vasyl
- [[PagedOut_010.pdf#page=23|Cool Galaxy]] – Stan Ragets
- [[PagedOut_010.pdf#page=25|Demoscene Logo Gallery]] – Lynx / Oranges^Nightfall
- [[PagedOut_010.pdf#page=27|Desire]] – Lynx / Oranges^Nightfall
- [[PagedOut_010.pdf#page=33|Flavour of Memories]] – Lynx / Oranges^Nightfall
- [[PagedOut_010.pdf#page=35|Interstitial]] – Stan Ragets
- [[PagedOut_010.pdf#page=42|L-Factory]] – Stan Ragets
- [[PagedOut_010.pdf#page=44|Nightfall Retrowave]] – Lynx / Oranges^Nightfall
- [[PagedOut_010.pdf#page=52|Oranges]] – Lynx / Oranges^Nightfall
- [[PagedOut_010.pdf#page=57|Ready for the Byte Fight]] – Vasyl
- [[PagedOut_010.pdf#page=61|Virii]] – Stan Ragets

## My thoughts
- 
