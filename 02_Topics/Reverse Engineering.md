---
type: topic
updated: 2026-12-26
---

# Reverse Engineering

## Overview
Understanding how compiled software, firmware and file formats work without the source code. In Paged Out! this goes from beginner tooling (radare2, Ghidra, Frida, GDB scripting) to obfuscation and anti-RE tricks, decompiler internals (FLIRT signatures, Sleigh) and game and copy-protection archaeology.

**55 Paged Out! articles** across 10 issues (#1: 8, #2: 6, #3: 6, #4: 5, #5: 4, #6: 4, #7: 4, #8: 4, #9: 10, #10: 4).

## Key ideas
- *(Fill in as you read articles, or ask Claude to synthesize from specific articles.)*

## Open questions
- 

## Sources
### [[Paged Out 01]]
- [[PagedOut_001_beta1.pdf#page=41|HOW TO: unboringly tease GoogleCTF 2019]] – ReverseiT
- [[PagedOut_001_beta1.pdf#page=42|HOW TO: easily get started with radare2]] – ReverseiT
- [[PagedOut_001_beta1.pdf#page=43|Crackme Solving for the Lazies]] – Julien Voisin
- [[PagedOut_001_beta1.pdf#page=44|Android Reverse Engineering]] – not-matthias
- [[PagedOut_001_beta1.pdf#page=45|anti-RE for fun]] – X3eRo0 and codacker
- [[PagedOut_001_beta1.pdf#page=46|Reverse Engineering File Format From Scratch]] – Ido Filus
- [[PagedOut_001_beta1.pdf#page=47|Back to the BASICs]] – Gynvael Coldwind
- [[PagedOut_001_beta1.pdf#page=49|AndroidProjectCreator]] – Max 'Libra' Kersten

### [[Paged Out 02]]
- [[PagedOut_002_beta2.pdf#page=43|A look inside Raspberry Pi hardware decoders licenses]] – Fabien Perigaud - @Synacktiv
- [[PagedOut_002_beta2.pdf#page=44|Ret-To-Python or How to solve Flare-On 6 wopr]] – Oddcoder
- [[PagedOut_002_beta2.pdf#page=45|Cheat (Engine) Python]] – Cesare Pizzi
- [[PagedOut_002_beta2.pdf#page=46|Looking at the RarVM]] – Pusty
- [[PagedOut_002_beta2.pdf#page=47|Control Flow Guard Teleportation]] – hh86
- [[PagedOut_002_beta2.pdf#page=48|Identifying crypto functions]] – Zeta Two

### [[Paged Out 03]]
- [[PagedOut_003_beta1.pdf#page=41|A PyKD tutorial for the less patient]] – Matteo Malvica
- [[PagedOut_003_beta1.pdf#page=42|Deceptive Python Decompilation]] – Calle "ZetaTwo" Svensson
- [[PagedOut_003_beta1.pdf#page=43|Trace memory references in your ELF PIE]] – Lorenzo Benelli
- [[PagedOut_003_beta1.pdf#page=44|EFFICIENT JOP GADGET SEARCH]] – Tiemoko Ballo
- [[PagedOut_003_beta1.pdf#page=45|BSOD colour change trick]] – David Kaplan
- [[PagedOut_003_beta1.pdf#page=46|Wrapping GDB with Python to Easily Capture Flags]] – ckrielle

### [[Paged Out 04]]
- [[PagedOut_004_beta1.pdf#page=41|Brotli Zip Archive]] – Xusheng Li
- [[PagedOut_004_beta1.pdf#page=43|Calculating VTL1 Heap Keys From VTL0]] – Yarden Shafir
- [[PagedOut_004_beta1.pdf#page=44|Headless GDB Scripting]] – Calle "ZetaTwo" Svensson
- [[PagedOut_004_beta1.pdf#page=45|Hooking Native Functions with Frida on Android]] – Mert Coskuner
- [[PagedOut_004_beta1.pdf#page=46|Inspecting Tcache Parsing]] – Giridhar Prasath R

### [[Paged Out 05]]
- [[PagedOut_005.pdf#page=48|About stack variables recognition and how to thwart it]] – Seekbytes
- [[PagedOut_005.pdf#page=49|Examining USB Copy Protection]] – Xusheng Li
- [[PagedOut_005.pdf#page=50|Lying with Sections]] – Calle "ZetaTwo" Svensson
- [[PagedOut_005.pdf#page=51|Revitalizing Binaries]] – Jimmy Koppel

### [[Paged Out 06]]
- [[PagedOut_006.pdf#page=60|Extracting arbitrary data scattered across binary ﬁle]] – k1selman
- [[PagedOut_006.pdf#page=61|Ghidra Sleigh]] – Rubens Brandão
- [[PagedOut_006.pdf#page=63|Memory Tracing for Reversing]] – Calle "ZetaTwo" Svensson
- [[PagedOut_006.pdf#page=64|Reviving an Excel 2000 Easter Egg]] – Xusheng Li

### [[Paged Out 07]]
- [[PagedOut_007.pdf#page=53|Disassembling with LLVM]] – Mikhail Sosonkin
- [[PagedOut_007.pdf#page=54|Obfuscating Crypto Constants]] – Calle "ZetaTwo" Svensson
- [[PagedOut_007.pdf#page=55|The 1st binary riddle of John Payload]] – John Payload
- [[PagedOut_007.pdf#page=56|Turning a GCC anti-debug trick into a LCE]] – Serexp

### [[Paged Out 08]]
- [[PagedOut_008.pdf#page=71|ARM64 Decompilation with Prolog]] – Sankrant Chaubey
- [[PagedOut_008.pdf#page=72|Hooking the Android Runtime with Frida]] – snocc
- [[PagedOut_008.pdf#page=73|Type-Guided LLVM Obfuscation]] – Calle "ZetaTwo" Svensson
- [[PagedOut_008.pdf#page=74|Vibe Reversing Python Bytecode]] – Bartłomiej Górkiewicz

### [[Paged Out 09]]
- [[PagedOut_009.pdf#page=58|Evolution of x86 Opcode Entropy]] – Daniel O'Malley
- [[PagedOut_009.pdf#page=59|Feeding Frenzy 2: unpacking a self-checksumming fish tank]] – Xusheng Li
- [[PagedOut_009.pdf#page=60|Finding TLS secrets in memory]] – kernelmethod
- [[PagedOut_009.pdf#page=62|Hex editing with dz6]] – Fernando Mercês
- [[PagedOut_009.pdf#page=63|Peeking inside a FLIRT signature]] – Nikhil Chapre (cosmos)
- [[PagedOut_009.pdf#page=64|Residue Number System for Obfuscation]] – Calle "ZetaTwo" Svensson
- [[PagedOut_009.pdf#page=65|Reviving The Symbols with Ghidra: Reconstructing Missing Library Types and Context]] – Iyed Mejri and Mohamed Khmissi
- [[PagedOut_009.pdf#page=66|Tiny Tracer for x86]] – Sebastian Eisenreich-Dietz
- [[PagedOut_009.pdf#page=67|Turbo Pascal 7 Overlays]] – Gynvael Coldwind
- [[PagedOut_009.pdf#page=68|Under the microscope: Medal of Honor: Underground (PlayStation)]] – Bo Bayles

### [[Paged Out 10]]
- [[PagedOut_010.pdf#page=62|Impossible Disassembly: Breaking disassembles interpretation]] – Z3bra
- [[PagedOut_010.pdf#page=63|The DWARF Virtual Machine]] – Dr Sapna V M
- [[PagedOut_010.pdf#page=64|The Last 5% Problem of Rewriting Software with AI]] – Xusheng Li
- [[PagedOut_010.pdf#page=65|Vectorized S-Box for Obfuscation]] – Calle "ZetaTwo" Svensson

