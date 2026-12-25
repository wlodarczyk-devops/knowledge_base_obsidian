---
type: topic
tags: [devops]
updated: 2026-12-26
---

# devops_MLOps

Part of [[devops_Start Here]].

## Overview
Running machine-learning systems in practice: packaging, serving and scaling models, pipelines, inference infrastructure and the **model supply chain**. The vault has no dedicated MLOps tutorials. What it has is mostly the **security side of ML infrastructure** (malicious model files, vulnerable serving tools) plus a few practical inference and serving pieces. Sources: [[Paged Out 05]]–[[Paged Out 09]] and the [[News and Links archive]].

## Key ideas
- **Model files are code.** Pickle-based formats execute code when loaded, which caused RCE in BentoML and many model-sharing risks. Safer formats like safetensors exist for this reason. ([[Paged Out 07]], [[2023-05-04]], [[2024-06-16]], [[2026-12-11]])
- **Serving tools are attack surface:** llama.cpp RPC/CORS bugs, Gradio file reads on Hugging Face Spaces, Jupyter privilege escalation, managed Airflow and SageMaker roles on AWS. ([[2025-04-06]], [[2026-09-27]], [[2024-07-02]], [[2026-03-09]], [[2025-08-04]], [[2026-03-31]])
- **Cheap inference is about memory management:** quantization, keeping models warm in RAM and scheduling what sits in VRAM. ([[Paged Out 09]])

## Sources

### Paged Out! (click to open the PDF at the article)
- [[PagedOut_007.pdf#page=12|Unveiling BentoML Pickle-Based Serialization]] – RCE (CVE-2024-2912) in a popular model packaging/serving framework, and why pickle-based model formats are flawed. [[Paged Out 07]]
- [[PagedOut_009.pdf#page=12|Musical Chairs in VRAM]] – scheduling which models sit in a 6 GB GPU when serving six inference "lanes" (quantization, warm staging in host RAM). [[Paged Out 09]]
- [[PagedOut_009.pdf#page=35|Edge AI on old mining silicon]] – running LLMs (llama.cpp/GGUF, Ollama), diffusion, vision and voice on a cheap AMD BC-250 board with Vulkan. [[Paged Out 09]]
- [[PagedOut_009.pdf#page=55|Using llama-index for a RAG with your own emails]] – building a local-first RAG pipeline so data never leaves your control. [[Paged Out 09]]
- [[PagedOut_009.pdf#page=14|The cuBLAS transposition trick]] – GPU matrix-multiplication detail relevant to LLM inference performance. [[Paged Out 09]]
- [[PagedOut_009.pdf#page=15|Trust Me, I'm Compiled]] – Ken Thompson's "trusting trust" applied to AI model supply-chain security. [[Paged Out 09]]
- [[PagedOut_010.pdf#page=32|The PS5-Based AMD APU Board BC-250 Runs ROCm Now]] – follow-up to the #9 article: kernel, firmware and rocBLAS patches get ROCm, PyTorch and llama.cpp running on the board, with ROCm vs. Vulkan results. [[Paged Out 10]]
- *Adjacent:* [[PagedOut_006.pdf#page=9|Foundation models and UNIX]] (gluing models into shell pipelines, [[Paged Out 06]]) · [[PagedOut_005.pdf#page=6|GPT in PyTorch]] (a GPT on one page, [[Paged Out 05]])

### Deployment, serving & LLMOps
- [[2021-04-19]] Introduction to Machine Learning Reliability Engineering
- [[2022-12-02]] SAI #03: Machine learning deployment types, Spark architecture
- [[2023-08-30]] Emerging Architectures for LLM Applications (a16z)
- [[2023-04-05]] llama.cpp: a 30B model in 5.8 GB of RAM (memory-mapped weights)
- [[2026-05-16]] How we cut LLM costs by 59% with prompt caching
- [[2026-07-25]] How to save millions by self-hosting LLMs
- [[2026-02-28]] The security paradox of local LLMs
- [[2023-04-22]] Writing security templates for Apache Airflow (pipeline orchestration)

### ML supply chain & infrastructure security
- [[2023-05-04]] Paws in the Pickle Jar: risk & vulnerability in the model-sharing ecosystem
- [[2024-06-16]] Exploiting ML models with pickle file attacks, part 1 (Trail of Bits)
- [[2026-12-11]] ModelShield – runtime behavioral detection of malicious ML models
- [[2021-11-24]] TensorFlow Python code injection: more eval woes
- [[2024-07-02]] Exploiting Gradio file reads to steal secrets from Hugging Face Spaces
- [[2026-09-01]] The Hugging Face incident and the road ahead
- [[2025-04-06]] llama.cpp RPC heap overflow → RCE (deeper write-up: [[2025-07-27]])
- [[2026-09-27]] llama.cpp, CORS and command execution
- [[2026-03-09]] Privilege escalation with Jupyter from the command line
- [[2026-02-20]] AI System Intrusion Methodology: attacking ML end-to-end, from source to service
- [[2026-03-15]] Julius: open-source LLM service fingerprinting
- [[2024-02-28]] LeftoverLocals: listening to LLM responses through leaked GPU memory
- [[2024-05-15]] LLMjacking: stolen cloud credentials used to abuse hosted LLMs

### On AWS (overlap with [[devops_AWS Cloud]])
- [[2026-03-31]] Privilege escalation with SageMaker and execution roles
- [[2025-08-04]] Getting RCE in Amazon MWAA (managed Apache Airflow)

## Open questions
-

## Related
[[Artificial Intelligence]] · [[devops_AWS Cloud]] · [[Security & Hacking]]
