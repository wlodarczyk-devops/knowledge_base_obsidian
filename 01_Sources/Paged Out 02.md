---
type: source
source_type: magazine
series: Paged Out!
issue: 2
released: "2019"
url: https://pagedout.institute/
file: "[[PagedOut_002_beta2.pdf]]"
author: Various (ed. Gynvael Coldwind / Paged Out! Institute)
date_added: 2026-12-21
topics:
  - "[[Hardware & Electronics]]"
  - "[[Low-level & OS Internals]]"
  - "[[Networks & SysAdmin]]"
  - "[[Programming]]"
  - "[[Reverse Engineering]]"
  - "[[Security & Hacking]]"
  - "[[Tech Culture & History]]"
---

# Paged Out! #2

Part of [[Paged Out!]] · PDF: [[PagedOut_002_beta2.pdf]] · 55 articles

## Summary
Programming takes up nearly half of this issue, with lots of small tricks: lambda calculus loops, Prolog static analysis, quines, C allocators, nix-shell workspaces and APL. On the security side there are x86/x64 and RISC-V shellcoding, Sigreturn-Oriented Programming, a SMEP bypass, Turing-complete SQL injection and fuzzing basics. The reverse-engineering articles cover Flare-On, RarVM and identifying crypto functions in binaries.

> [!note] How this summary was made
> Based on the editorial and the full article index. Individual articles are not summarized yet: ask Claude to *"summarize the X article from Paged Out 02"* for a deep dive.

## Highlights
- [[PagedOut_002_beta2.pdf#page=7|The anatomy of x86 instruction]] – Tomasz Grysztar
- [[PagedOut_002_beta2.pdf#page=54|Sigreturn-Oriented Programming]] – Codacker
- [[PagedOut_002_beta2.pdf#page=50|Fuzzing Essentials]] – Michael
- [[PagedOut_002_beta2.pdf#page=48|Identifying crypto functions]] – Zeta Two
- [[PagedOut_002_beta2.pdf#page=57|RISC-V Shellcoding Cheatsheet]] – chrysh

## Article index
Click a title to open the PDF at that page.

### Algorithms → [[Programming]]
- [[PagedOut_002_beta2.pdf#page=6|Asymptotic Arithmetic Coding for Trees]] – Steven Wittens

### Assembly → [[Low-level & OS Internals]]
- [[PagedOut_002_beta2.pdf#page=7|The anatomy of x86 instruction]] – Tomasz Grysztar
- [[PagedOut_002_beta2.pdf#page=8|C as a portable assembly - Porting 32-bit assembly code to 64-bit]] – Michael Maltsev
- [[PagedOut_002_beta2.pdf#page=9|Baking really good x86/x64 shellcode for Windows]] – hh86

### Electronics → [[Hardware & Electronics]]
- [[PagedOut_002_beta2.pdf#page=10|Hacking 3.3V USB TTL Serial Adapters To Operate At 1.8V]] – Nyz

### Food for Thought → [[Tech Culture & History]]
- [[PagedOut_002_beta2.pdf#page=63|An article for Paged Out! about how to write an article for Paged Out!]] – Renzo (rd235) Davoli/V² team

### GameDev → [[Programming]]
- [[PagedOut_002_beta2.pdf#page=11|How did I force Unity to unload native plugins]] – Wojciech Litewka
- [[PagedOut_002_beta2.pdf#page=12|A Simple Tile-Based Game Engine With LÖVE]] – Rendello

### OS Internals → [[Low-level & OS Internals]]
- [[PagedOut_002_beta2.pdf#page=13|Faking kernel pointers as user pointers]] – tammela
- [[PagedOut_002_beta2.pdf#page=14|How Much Has *NIX Changed?]] – Sean S Haas

### Programming
- [[PagedOut_002_beta2.pdf#page=15|Ad-hoc workspaces with nix-shell]] – Artur Cygan
- [[PagedOut_002_beta2.pdf#page=17|Windows Script Chimera]] – Paweł Srokosz
- [[PagedOut_002_beta2.pdf#page=18|The Dork's unofficial guide to scripting Slack]] – CVS / TheCodeArtist
- [[PagedOut_002_beta2.pdf#page=19|Traveling Back in Time (in Conway's Game of Life)]] – Cornelius Aschermann
- [[PagedOut_002_beta2.pdf#page=20|An artisanal QR code]] – Alok Menghrajani
- [[PagedOut_002_beta2.pdf#page=21|Super Simple but Efficient C Allocator]] – Agoston Szepessy
- [[PagedOut_002_beta2.pdf#page=22|Easy TOTP 2fa for SSH bash shells]] – Garcia-Jimenez, Santiago
- [[PagedOut_002_beta2.pdf#page=23|Looping with Untyped Lambda Calculus in Python and Go]] – Cornelius Diekmann
- [[PagedOut_002_beta2.pdf#page=24|Quick n' dirty static analysis with Prolog]] – Yonatan Offek
- [[PagedOut_002_beta2.pdf#page=25|Using a MIDI controller to control your system's volume]] – Alejandro Morales
- [[PagedOut_002_beta2.pdf#page=26|Abusing C – Have Fun!]] – faehnrich
- [[PagedOut_002_beta2.pdf#page=28|Programming with 1’s and 0’s]] – Steven Goodwin
- [[PagedOut_002_beta2.pdf#page=29|Adding a yield statement to your Go programs - an annotated preprocessor]] – kele
- [[PagedOut_002_beta2.pdf#page=30|emergency serial console]] – bison
- [[PagedOut_002_beta2.pdf#page=31|Tracing Recipes!]] – Mariusz Zaborski
- [[PagedOut_002_beta2.pdf#page=32|Rule 30 in APL]] – JADR
- [[PagedOut_002_beta2.pdf#page=33|Python Server Profiling: A quick guide (with real data)]] – Shay Nehmad
- [[PagedOut_002_beta2.pdf#page=34|ZALGO TEXT DISCORD BOT IN 17 LINES OF PYTHON]] – Gaven Rendell
- [[PagedOut_002_beta2.pdf#page=35|Prime quine]] – Martin & Freddie
- [[PagedOut_002_beta2.pdf#page=36|STRCASE: A practical support for Multiway branches (switch)]] – Renzo (rd235) Davoli/V² team
- [[PagedOut_002_beta2.pdf#page=37|execs: the missing exec functions in the standard C library]] – Renzo (rd235) Davoli/V² team
- [[PagedOut_002_beta2.pdf#page=39|NLINLINE: network configuration must be simple, inlined and via]] – Renzo (rd235) Davoli/V² team
- [[PagedOut_002_beta2.pdf#page=40|Draw over screen]] – streanger
- [[PagedOut_002_beta2.pdf#page=41|What If - We tried to malloc infinitely?]] – Poda
- [[PagedOut_002_beta2.pdf#page=42|Spooky Fizz Buzz]] – Alok Menghrajani

### Reverse Engineering
- [[PagedOut_002_beta2.pdf#page=43|A look inside Raspberry Pi hardware decoders licenses]] – Fabien Perigaud - @Synacktiv
- [[PagedOut_002_beta2.pdf#page=44|Ret-To-Python or How to solve Flare-On 6 wopr]] – Oddcoder
- [[PagedOut_002_beta2.pdf#page=45|Cheat (Engine) Python]] – Cesare Pizzi
- [[PagedOut_002_beta2.pdf#page=46|Looking at the RarVM]] – Pusty
- [[PagedOut_002_beta2.pdf#page=47|Control Flow Guard Teleportation]] – hh86
- [[PagedOut_002_beta2.pdf#page=48|Identifying crypto functions]] – Zeta Two

### Security/Hacking → [[Security & Hacking]]
- [[PagedOut_002_beta2.pdf#page=49|Turing-Complete SQL Injections with SQLVM]] – Keyhan Vakil
- [[PagedOut_002_beta2.pdf#page=50|Fuzzing Essentials]] – Michael
- [[PagedOut_002_beta2.pdf#page=51|How to get a free HackYeah2019 ticket?]] – Dariusz Smigiel
- [[PagedOut_002_beta2.pdf#page=52|A story of a SMEP bypass]] – Lucas Dominikow
- [[PagedOut_002_beta2.pdf#page=53|Creating a Backdoored App for Pentesting]] – Kartik Sharma
- [[PagedOut_002_beta2.pdf#page=54|Sigreturn-Oriented Programming]] – Codacker
- [[PagedOut_002_beta2.pdf#page=55|Gigacage]] – phakeobj
- [[PagedOut_002_beta2.pdf#page=56|Royal Flags Wave Kings Above]] – Hristijan Lubeski
- [[PagedOut_002_beta2.pdf#page=57|RISC-V Shellcoding Cheatsheet]] – chrysh
- [[PagedOut_002_beta2.pdf#page=58|Intercept Android app traffic with Burp suite]] – Edoardo Pigaiani
- [[PagedOut_002_beta2.pdf#page=59|picoCTF 2019 - The JavaScript Kiddie writeup]] – radekk

### SysAdmin → [[Networks & SysAdmin]]
- [[PagedOut_002_beta2.pdf#page=60|Peering AWS VPCs]] – Isabeau K.
- [[PagedOut_002_beta2.pdf#page=61|cURL- tips to remember]] – Bartosz 'Bart' Szczepański
- [[PagedOut_002_beta2.pdf#page=62|Deprecating set-uid - Capability DO]] – D/V²team

## My thoughts
- 
