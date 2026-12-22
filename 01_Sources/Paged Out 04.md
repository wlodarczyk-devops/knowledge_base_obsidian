---
type: source
source_type: magazine
series: Paged Out!
issue: 4
released: "2024"
url: https://pagedout.institute/
file: "[[PagedOut_004_beta1.pdf]]"
author: Various (ed. Gynvael Coldwind / Paged Out! Institute)
date_added: 2026-12-21
topics:
  - "[[Cryptography]]"
  - "[[File Formats]]"
  - "[[Hardware & Electronics]]"
  - "[[Low-level & OS Internals]]"
  - "[[Programming]]"
  - "[[Retro & Demoscene]]"
  - "[[Reverse Engineering]]"
  - "[[Security & Hacking]]"
  - "[[Tech Culture & History]]"
---

# Paged Out! #4

Part of [[Paged Out!]] · PDF: [[PagedOut_004_beta1.pdf]] · 56 articles

## Summary
This issue introduces an Art section. Security is the largest part: the XZ backdoor (CVE-2024-3094), WAF bypasses with Bash, format string bugs, Python pickle abuse, crypto drainers and leaking KASLR from guest VMs. There are also type-level programming, Python internals, Frida hooking on Android, intros to elliptic curves and quantum RNG, and demoscene pieces (Atari ST, the smol linker).

> [!note] How this summary was made
> Based on the editorial and the full article index. Individual articles are not summarized yet: ask Claude to *"summarize the X article from Paged Out 04"* for a deep dive.

## Highlights
- [[PagedOut_004_beta1.pdf#page=64|XZ Outbreak (CVE-2024-3094)]] – Thomas Roccia
- [[PagedOut_004_beta1.pdf#page=54|Format String Vulns for hackers in a hurry]] – sunbather
- [[PagedOut_004_beta1.pdf#page=45|Hooking Native Functions with Frida on Android]] – Mert Coskuner
- [[PagedOut_004_beta1.pdf#page=11|Vuln-Based Intro to Elliptic Curves]] – Yoni Rozenshein
- [[PagedOut_004_beta1.pdf#page=48|Building a portable blue team home lab]] – Marko Andrejić

## Article index
Click a title to open the PDF at that page.

### Assembly → [[Low-level & OS Internals]]
- [[PagedOut_004_beta1.pdf#page=6|Python runs shellcode]] – Gynvael Coldwind, Łukasz Olejnik

### Cryptography
- [[PagedOut_004_beta1.pdf#page=7|Exploring basic cryptography in games]] – Aga
- [[PagedOut_004_beta1.pdf#page=8|Generating Identicons from SHA-256 hashes]] – Kamil Rusin
- [[PagedOut_004_beta1.pdf#page=10|Quantum Random Number Generation]] – Tomasz Rybotycki
- [[PagedOut_004_beta1.pdf#page=11|Vuln-Based Intro to Elliptic Curves]] – Yoni Rozenshein

### Demoscene → [[Retro & Demoscene]]
- [[PagedOut_004_beta1.pdf#page=12|Human Shader]] – Inigo Quilez
- [[PagedOut_004_beta1.pdf#page=13|Why You Should Get An ATARI ST In 2024!]] – Sébastien LARNAC / STS
- [[PagedOut_004_beta1.pdf#page=14|smol: the Shoddy Minsize-Oriented Linker]] – PoroCYon

### File Formats
- [[PagedOut_004_beta1.pdf#page=15|A couple of obscure executable formats]] – minexew
- [[PagedOut_004_beta1.pdf#page=17|BPPB: A bplist-protobuf polyglot recipe]] – Shai Shapira

### Hardware → [[Hardware & Electronics]]
- [[PagedOut_004_beta1.pdf#page=19|How collisions are avoided in a multi-master CAN bus?]] – Wojciech Kochański
- [[PagedOut_004_beta1.pdf#page=20|You Wouldn't Gamble on a Router]] – Luke M

### History → [[Tech Culture & History]]
- [[PagedOut_004_beta1.pdf#page=21|What ransomware groups are doing with stolen money?]] – Katarzyna Brzozowska

### Programming
- [[PagedOut_004_beta1.pdf#page=22|5 Little Programming Tricks]] – tick
- [[PagedOut_004_beta1.pdf#page=24|Apparently I didn't understand cPython's INPLACE_ADD and then someone stole it!]] – Gynvael Coldwind
- [[PagedOut_004_beta1.pdf#page=25|Brittle Green Threads]] – Tali Auster
- [[PagedOut_004_beta1.pdf#page=26|EasyTr0n]] – Garcia-Jimenez, Santiago
- [[PagedOut_004_beta1.pdf#page=28|Generate ASCII-Root-Art using formal grammar and randomness]] – Jana Marie
- [[PagedOut_004_beta1.pdf#page=30|Ma, why is dict() slower than {} in Python?]] – Kamil Rusin
- [[PagedOut_004_beta1.pdf#page=31|More Type-level programming]] – Alok Menghrajani
- [[PagedOut_004_beta1.pdf#page=32|Puzzles as Algorithmic Problems]] – Alperen Keles
- [[PagedOut_004_beta1.pdf#page=33|Quick introduction to model-based design in C]] – Szymon Morawski
- [[PagedOut_004_beta1.pdf#page=34|Tiny "One Time Paste" The PHP Way]] – Kamil Uptas
- [[PagedOut_004_beta1.pdf#page=35|Truly Terrible Template Arithmetic]] – Tali Auster
- [[PagedOut_004_beta1.pdf#page=37|Type-level programming]] – Alok Menghrajani
- [[PagedOut_004_beta1.pdf#page=39|Using a C++ library in a Python script]] – Artur Nowicki

### Retro → [[Retro & Demoscene]]
- [[PagedOut_004_beta1.pdf#page=40|The FM RF Archival Method; The End of Analog Media Digitisation!]] – Harry P. Munday

### Reverse Engineering
- [[PagedOut_004_beta1.pdf#page=41|Brotli Zip Archive]] – Xusheng Li
- [[PagedOut_004_beta1.pdf#page=43|Calculating VTL1 Heap Keys From VTL0]] – Yarden Shafir
- [[PagedOut_004_beta1.pdf#page=44|Headless GDB Scripting]] – Calle "ZetaTwo" Svensson
- [[PagedOut_004_beta1.pdf#page=45|Hooking Native Functions with Frida on Android]] – Mert Coskuner
- [[PagedOut_004_beta1.pdf#page=46|Inspecting Tcache Parsing]] – Giridhar Prasath R

### Security/Hacking → [[Security & Hacking]]
- [[PagedOut_004_beta1.pdf#page=47|Bash Techniques to bypass a WAF!]] – Stephen Huggard
- [[PagedOut_004_beta1.pdf#page=48|Building a portable blue team home lab]] – Marko Andrejić
- [[PagedOut_004_beta1.pdf#page=50|Carrot disclosure]] – Julien "jvoisin" Voisin
- [[PagedOut_004_beta1.pdf#page=51|Drainers: Signing the Crypto Devil’s Contract]] – Bitso Quetzal Team
- [[PagedOut_004_beta1.pdf#page=53|EasyNiceWorm]] – Garcia-Jimenez, Santiago
- [[PagedOut_004_beta1.pdf#page=54|Format String Vulns for hackers in a hurry]] – sunbather
- [[PagedOut_004_beta1.pdf#page=56|How a variable name caused a critical vulnerability]] – Robbe Van Roey / PinkDraconian
- [[PagedOut_004_beta1.pdf#page=57|IpFire RouterFirewall-IPS]] – fabio carletti aka ryuw
- [[PagedOut_004_beta1.pdf#page=58|Leaking Host KASLR from Guest VMs Using Tagged TLB]] – Reno Robert
- [[PagedOut_004_beta1.pdf#page=60|PSV-2020-0595: Post Authentication Command Injection on Netgear Router]] – Touhid M Shaikh
- [[PagedOut_004_beta1.pdf#page=61|Pickle Schizophrenia]] – bemodtwz
- [[PagedOut_004_beta1.pdf#page=62|Removing Editing Restrictions from Office Documents]] – Frank Seifferth
- [[PagedOut_004_beta1.pdf#page=63|Trojan Code]] – pi3ch
- [[PagedOut_004_beta1.pdf#page=64|XZ Outbreak (CVE-2024-3094)]] – Thomas Roccia
- [[PagedOut_004_beta1.pdf#page=65|mFT: Malicious Fungible Tokens]] – Mauro Eldritch

### Art
- [[PagedOut_004_beta1.pdf#page=9|Chaos to Control]] – Mark G-hamm Artist
- [[PagedOut_004_beta1.pdf#page=18|Headed back]] – Killer Rabbit
- [[PagedOut_004_beta1.pdf#page=23|Past Tense]] – GodLike
- [[PagedOut_004_beta1.pdf#page=29|Peaceful Waves (top), City Lights (bottom)]] – Mich-Spich
- [[PagedOut_004_beta1.pdf#page=36|Pixel Art VFX! and Cube Skulls]] – Matthieu Rappeneau
- [[PagedOut_004_beta1.pdf#page=42|Space Elevator]] – 6VCR
- [[PagedOut_004_beta1.pdf#page=52|Suburbs]] – Killer Rabbit
- [[PagedOut_004_beta1.pdf#page=59|Tranquility at last]] – Killer Rabbit
- [[PagedOut_004_beta1.pdf#page=66|Warmth]] – Killer Rabbit

## My thoughts
- 
