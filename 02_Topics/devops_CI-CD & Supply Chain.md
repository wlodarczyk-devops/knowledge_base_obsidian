---
type: topic
tags: [devops]
updated: 2026-12-29
---

# devops_CI-CD & Supply Chain

Part of [[devops_Start Here]].

## Overview
Pipelines and the software supply chain: CI basics, GitHub Actions pitfalls, package-registry worms and dependency confusion, and attacks on Jenkins/GitLab/TeamCity. This is one of the richest areas in the archive.

## ⭐ Start with these
- [[PagedOut_004_beta1.pdf#page=64|XZ Outbreak (CVE-2024-3094)]] – Thomas Roccia · [[Paged Out 04]] — *the xz backdoor, the supply-chain story of the decade, on one page*
- [[2025-12-12]] [Breaking change on GitHub Actions pull_request_target](https://blog.richardfan.xyz/2025/11/17/github-actions-pull-request-target-changes.html) — *GitHub's breaking change to pull_request_target, and why it matters*
- [[2022-12-20]] [Hijacking GitHub Repositories by Deleting and Restoring Them](https://blog.nietaanraken.nl/posts/gitub-popular-repository-namespace-retirement-bypass/) — *hijacking GitHub repositories by deleting and restoring them*
- [[PagedOut_008.pdf#page=60|The Reproducibility Charade]] – Farid Zakaria · [[Paged Out 08]] — *why reproducible builds are harder than they look*
- [[2026-03-23]] [Split-Second Side Doors: How Bot-Delegated TOCTOU Breaks The CI/CD Threat Model](https://boostsecurity.io/blog/split-second-side-doors-how-bot-delegated-toctou-breaks-the-cicd-threat-model) — *bot-delegated TOCTOU: how automation breaks the CI/CD threat model*

## Sources
### CI basics & practices
- [[2021-01-14]] [The basics of CI: How to run jobs sequentially, in parallel, or out of order](https://about.gitlab.com/blog/2020/12/10/basics-of-gitlab-ci-updated/)
- [[2021-02-25]] [How merge trains work at GitLab](https://about.gitlab.com/blog/2020/12/14/merge-trains-explained/)
- [[PagedOut_003_beta1.pdf#page=22|A minimal Version Control and Continuous Deployment Server with Git and Bash]] – A minimal Version Control and Continuous Deployment Server with Git · [[Paged Out 03]]
- [[PagedOut_008.pdf#page=35|CI/CD Integration for Physical FPGA Testing of a RISC-V Core]] – Pedro Pereira Cecilio Ventura · [[Paged Out 08]]
- [[PagedOut_008.pdf#page=60|The Reproducibility Charade]] – Farid Zakaria · [[Paged Out 08]]
- [[2023-02-03]] [Implementing Nuclei into your GitHub CI/CD pipelines](https://blog.projectdiscovery.io/implementing-nuclei-into-your-github-ci-cd-for-scanning-live-web-applications/)
- [[2026-11-22]] [Tutorial: Security scanning in air-gapped environments](https://about.gitlab.com/blog/tutorial-security-scanning-in-air-gapped-environments/)
- [[2021-11-16]] [Fully open-source security audit for project dependencies based on known vulnerabilities and advisorie](https://github.com/AppThreat/dep-scan)
- [[PagedOut_010.pdf#page=54|Wrangling environment variables (as boot time dependencies)]] – Benjamin Wil · [[Paged Out 10]] — *a missing TZDIR on new servers breaks production; check env vars at boot*

### GitHub Actions
- [[PagedOut_006.pdf#page=71|Catching GitHub Actions security fails with zizmor]] – William Woodruff · [[Paged Out 06]]
- [[PagedOut_008.pdf#page=85|Racing GitHub Workflows For Tokens]] – Gaetan Ferry · [[Paged Out 08]]
- [[2025-12-12]] [Breaking change on GitHub Actions pull_request_target](https://blog.richardfan.xyz/2025/11/17/github-actions-pull-request-target-changes.html)
- [[2022-10-26]] [Sysdig TRT uncovers massive cryptomining operation leveraging GitHub Actions](https://sysdig.com/blog/massive-cryptomining-operation-github-actions/)
- [[2025-10-21]] [The GhostAction Campaign: 3,325 Secrets Stolen Through Compromised GitHub Workflows](https://blog.gitguardian.com/ghostaction-campaign-3-325-secrets-stolen/)
- [[2026-03-05]] [hackerbot-claw: An AI-Powered Bot Actively Exploiting GitHub Actions - Microsoft, DataDog, and CNCF Projects Hit So Far](https://www.stepsecurity.io/blog/hackerbot-claw-github-actions-exploitation)
- [[2026-07-15]] [Megalodon: Mass GitHub Repo Backdooring via CI Workflows](https://safedep.io/megalodon-mass-github-repo-backdooring-ci-workflows/)
- [[2026-04-14]] [Bypassing egress filtering in BullFrog GitHub Action](https://devansh.bearblog.dev/bullfrog-dns-pipelining/)
- [[2026-11-27]] [Backdooring the next release of Codex through GitHub Action pipeline exploit chaining](https://depi.security/blog/20261111-backdooring-codex/)
- [[2026-10-29]] [New Evidence Shows LiteLLM Secret-Stealing Workflows Ran 11 Days Before Supply Chain Attack](https://socket.dev/blog/litellm-attack-timeline)
- [[2026-03-23]] [Split-Second Side Doors: How Bot-Delegated TOCTOU Breaks The CI/CD Threat Model](https://boostsecurity.io/blog/split-second-side-doors-how-bot-delegated-toctou-breaks-the-cicd-threat-model)
- [[2026-06-17]] [SmokedMeat: A Red Team Tool to Hack Your Pipelines First](https://labs.boostsecurity.io/articles/introducing-smokedmeat/)

### Package registries & dependency attacks
- [[2020-12-27]] [Software Supply Chain Compromises- A Living Dataset](https://github.com/IQTLabs/software-supply-chain-compromises)
- [[2020-11-14]] [Hunting for Malicious Packages on PyPI](https://jordan-wright.com/blog/post/2020-11-12-hunting-for-malicious-packages-on-pypi/)
- [[2022-11-16]] [Finding malicious PyPI packages through static code analysis: Meet GuardDog](https://securitylabs.datadoghq.com/articles/guarddog-identify-malicious-pypi-packages/)
- [[2021-02-21]] [Python wheel-jacking in supply chain attacks](https://www.vdoo.com/blog/python-wheel-jacking-supply-chain-attacks)
- [[2021-04-01]] [Universal “netmask” npm package, used by 270,000+ projects](https://sick.codes/universal-netmask-npm-package-used-by-270000-projects-vulnerable-to-octal-input-data-server-side-request-forgery-remote-file-inclusion-local-file-inclusion-and-more-cve-2021-28918/)
- [[2022-06-02]] [npm security update: Attack campaign using stolen OAuth tokens](https://github.blog/2022-05-26-npm-security-update-oauth-tokens/)
- [[2023-09-13]] [Remote Code Execution through Dependency Confusion using Burpsuite Extension](https://jineeshak.github.io/posts/Dependency-Confusion/)
- [[2026-06-05]] [The 9.3 Critical Vulnerability Microsoft Dismissed: A Dependency Confusion Story](https://www.wahidfayad.com/blog.html?post=microsoft-dependency-confusion)
- [[2025-02-21]] [Go Supply Chain Attack: Malicious Package Exploits Go Module Proxy Caching for Persistence](https://socket.dev/blog/malicious-package-exploits-go-module-proxy-caching-for-persistence)
- [[2026-03-21]] [Live Updates: Sha1-Hulud, The Second Coming - Hundreds of NPM Packages Compromised](https://www.koi.ai/incident/live-updates-sha1-hulud-the-second-coming-hundred-npm-packages-compromised)
- [[2026-08-04]] [Miasma npm Supply Chain Attack: Self-Spreading Worm via Phantom Gyp](https://www.stepsecurity.io/blog/binding-gyp-npm-supply-chain-attack-spreads-like-worm)
- [[2026-06-11]] [Hades Cluster PyPI Worm Abuses Python Startup Hooks](https://haltingproblems.com/analysis/hades-cluster-pypi-startup-hook-compromise/)
- [[2026-05-10]] [First Week, First Hack: Compromising a Package with 40 Million Weekly Downloads](https://www.landh.tech/blog/20260402-img-colour-supply-chain-hack/)
- [[2025-04-10]] [How We Hacked a Software Supply Chain for $50K](https://www.landh.tech/blog/20250211-hack-supply-chain-for-50k/)

### CI servers (Jenkins, GitLab, TeamCity, Azure DevOps)
- [[2021-07-25]] [Notes about attacking Jenkins servers](https://github.com/gquere/pwn_jenkins)
- [[2023-01-12]] [How to Continuously Detect Vulnerable Jenkins Plugins to Avoid a Software Supply Chain Attack](https://www.legitsecurity.com/blog/how-to-continuously-detect-vulnerable-jenkins-plugins-to-avoid-a-software-supply-chain-attack)
- [[2024-10-10]] [Analysis of CVE-2024-43044 — From file read to RCE in Jenkins through agents](https://blog.convisoappsec.com/en/analysis-of-cve-2024-43044/)
- [[2023-09-29]] [Source Code at Risk: Critical Code Vulnerability in CI/CD Platform TeamCity](https://www.sonarsource.com/blog/teamcity-vulnerability/)
- [[2021-10-29]] [GitLab CE CVE-2021-22205 in the wild](https://security.humanativaspa.it/gitlab-ce-cve-2021-22205-in-the-wild/)
- [[2025-01-16]] [Ruby-SAML / GitLab Authentication Bypass (CVE-2024-45409)](https://projectdiscovery.io/blog/ruby-saml-gitlab-auth-bypass)
- [[2023-05-02]] [Azure DevOps CICD Pipelines - Command Injection with Parameters, Variables and a discussion on Runner hijacking](https://pulsesecurity.co.nz/advisories/Azure-Devops-Command-Injection)
- [[2024-07-02]] [Zip Slip meets Artifactory: A Bug Bounty Story](https://karmainsecurity.com/zip-slip-meets-artifactory-a-bug-bounty-story)
- [[2021-09-25]] [Anatomy of a Cloud Infrastructure Attack via a Pull Request](https://goteleport.com/blog/hack-via-pull-request/)

### Notable incidents
- [[PagedOut_004_beta1.pdf#page=64|XZ Outbreak (CVE-2024-3094)]] – Thomas Roccia · [[Paged Out 04]]
- [[2024-12-29]] [Compromising OpenWrt Supply Chain via Truncated SHA-256 Collision and Command Injection](https://flatt.tech/research/posts/compromising-openwrt-supply-chain-sha256-collision/)
- [[2022-11-18]] [Leaked Intel Boot Guard keys: What happened? How does it affect the software supply chain?](https://binarly.io/posts/Leaked_Intel_Boot_Guard_keys_What_happened_How_does_it_affect_the_software_supply_chain/index.html)
- [[2023-04-03]] [VS Code hack shows how supply chain attacks can extend to other software development tools](https://www.reversinglabs.com/blog/vs-code-ide-hack-how-supply-chain-attacks-can-proliferate-between-developer-ecosystems)
- [[2022-11-06]] [Greater Fool Supply-Chain Crisis](https://blog.dshr.org/2022/11/greater-fool-supply-chain-crisis.html)
- [[2026-08-08]] [Poisoning Claude Code: One GitHub Issue to Break the Supply Chain](https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/)
- [[2022-12-20]] [Hijacking GitHub Repositories by Deleting and Restoring Them](https://blog.nietaanraken.nl/posts/gitub-popular-repository-namespace-retirement-bypass/)
- [[2022-04-27]] [How we lost 54k GitHub star](https://httpie.io/blog/stardust)

### Secrets in repos
- [[2025-05-02]] [How to scan a full commit history to detect sensitive secrets](https://about.gitlab.com/blog/2025/02/06/how-to-scan-a-full-commit-history-to-detect-sensitive-secrets/)
- [[2025-09-15]] [Guest Post: How I Scanned all of GitHub’s “Oops Commits” for Leaked Secrets](https://trufflesecurity.com/blog/guest-post-how-i-scanned-all-of-github-s-oops-commits-for-leaked-secrets)
- [[2026-12-23]] [betterleaks - Find leaked secrets everywhere](https://github.com/betterleaks/betterleaks)

## My notes
- 
