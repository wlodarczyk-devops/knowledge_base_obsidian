---
type: topic
tags: [devops]
updated: 2026-12-21
---

# devops_Containers & Kubernetes

Part of [[devops_Start Here]].

## Overview
Docker and Kubernetes from both sides: how containers really work, running clusters at scale, and why a container is not a strong security boundary.

## ⭐ Start with these
- [[2022-03-14]] [Linux containers in 500 lines of code](https://blog.lizzie.io/linux-containers-in-500-loc.html) — *Linux containers in 500 lines of code*
- [[2024-09-20]] [How Container Networking Works: a Docker Bridge Network From Scratch](https://labs.iximiuz.com/tutorials/container-networking-from-scratch) — *container networking: a Docker bridge network built from scratch*
- [[2021-02-17]] [Kubernetes Failure Stories](https://k8s.af/) — *a curated collection of real Kubernetes failure stories*
- [[2023-12-12]] [Breaking out of Docker via runC – Explaining CVE-2019-5736](https://unit42.paloaltonetworks.com/breaking-docker-via-runc-explaining-cve-2019-5736/) — *the runC escape (CVE-2019-5736) explained step by step*
- [[2026-09-27]] [Containers Are No Longer a Security Boundary](https://depthfirst.com/research/containers-are-no-longer-safe) — *'Containers are no longer a security boundary'*

## Sources
### How it works
- [[2022-03-14]] [Linux containers in 500 lines of code](https://blog.lizzie.io/linux-containers-in-500-loc.html)
- [[2024-09-20]] [How Container Networking Works: a Docker Bridge Network From Scratch](https://labs.iximiuz.com/tutorials/container-networking-from-scratch)
- [[2022-10-03]] [Deep into Container — How Kubernetes works with Container Runtime](https://faun.pub/kubernetes-story-how-kubernetes-works-with-container-runtime-ce618a306f64)
- [[2024-12-17]] [Docker Containers vs. Kubernetes Pods - Taking a Deeper Look](https://labs.iximiuz.com/tutorials/containers-vs-pods)
- [[PagedOut_003_beta1.pdf#page=58|How to explain Kubernetes to 10-year-olds?]] – (alias: Brzozova) · [[Paged Out 03]]
- [[2020-11-10]] [The Kubernetes Handbook](https://www.freecodecamp.org/news/the-kubernetes-handbook/)
- [[2020-11-10]] [The Docker Handbook](https://www.freecodecamp.org/news/the-docker-handbook/)
- [[2022-02-18]] [Linux virtual machines, typically on macOS, for running containerd](https://github.com/lima-vm/lima)
- [[2026-04-18]] [A Decade of Docker Containers](https://cacm.acm.org/research/a-decade-of-docker-containers/)

### Running in production
- [[2021-02-17]] [Kubernetes Failure Stories](https://k8s.af/)
- [[2023-05-04]] [How we consistently manage hundreds of Kubernetes clusters across the globe](https://tech.deliveryhero.com/how-we-consistently-manage-hundreds-of-kubernetes-clusters-across-the-globe/)
- [[2022-11-12]] [Argo Rollouts at scale: Bringing Automated Rollbacks to 2,100+ services at Monzo](https://monzo.com/blog/2022/11/02/argo-rollouts-at-scale)
- [[2023-09-05]] [Choosing a CNI for Kubernetes](https://deploy.equinix.com/developers/guides/choosing-a-cni-for-kubernetes/)
- [[2021-03-05]] [Kubernetes Operators pros and cons – the good, the bad and the ugly](https://digitalis.io/blog/kubernetes/kubernetes-operators-pros-and-cons/)
- [[2021-03-19]] [Build a Kubernetes Operator in 10 minutes with Operator SDK](https://opensource.com/article/20/3/kubernetes-operator-sdk)
- [[2021-10-15]] [Trigger a Kubernetes HPA with Prometheus metrics](https://sysdig.com/blog/kubernetes-hpa-prometheus/)
- [[2022-02-10]] [Autoscaling Databa ses in Kubernetes for MongoDB, MySQL, and PostgreSQL](https://www.percona.com/blog/2021/06/23/autoscaling-databases-in-kubernetes-for-mongodb-mysql-and-postgresql/?twclid=11490314187977142273)
- [[2022-09-16]] [Private DBaaS with Free Kubernetes Cluster](https://www.percona.com/blog/private-dbaas-with-free-kubernetes-cluster/)
- [[2020-09-01]] [Testcontainers is a Java library that supports JUnit tests, providing lightweight, throwaway instances of common databases](https://www.testcontainers.org/)

### Resource limits (the JVM trap)
- [[2020-10-04]] [Java in a Container: Resource Allocation Guidelines](https://www.ccampo.me/java/docker/containers/kubernetes/2019/10/31/java-in-a-container.html)
- [[2023-02-17]] [The importance of limits for containerised JVM applications](https://blog.viascom.dev/the-importance-of-limits-for-containerised-jvm-applications-94c51e730059)
- [[2020-12-29]] [Best practices: Java memory arguments for Containers](https://blog.ycrash.io/2020/11/23/best-practices-java-memory-arguments-for-containers/)
- [[2024-10-24]] [A Deeper Look into Node.js Docker Images: Help, My Node Image Has Python!](https://labs.iximiuz.com/tutorials/how-to-choose-nodejs-container-image)

### Hardening & scanning
- [[2020-11-05]] [A Practical Introduction to Container Security](https://cloudberry.engineering/article/practical-introduction-container-security/)
- [[2021-03-17]] [Docker Security Cheat Sheet¶](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [[2024-04-29]] [Docker Security – Step-by-Step Hardening (Docker Hardening)](https://reynardsec.com/en/docker-platform-security-step-by-step-hardening/)
- [[2020-12-27]] [Harden Docker with CIS – P3 Docker daemon configuration – Part 2](https://blog.jtnydv.com/harden-docker-with-cis-p3-docker-daemon-configuration-part-2/)
- [[2021-09-01]] [Kubescape is the first tool for testing if Kubernetes is deployed securely as defined in Kubernetes Hardening Guidance by NSA and CISA](https://github.com/armosec/kubescape)
- [[2021-06-24]] [A Blazing fast Security Auditing tool for Kubernetes](https://github.com/vchinnipilli/kubestriker)
- [[2022-04-21]] [Scanner for vulnerabilities in container images, file systems](https://github.com/aquasecurity/trivy)
- [[2022-09-20]] [Find secrets and passwords in container images and file systems](https://github.com/deepfence/SecretScanner)
- [[2023-02-21]] [Enforcing Kubernetes Best Practices using Kyverno and Argo CD](https://akuity.io/blog/argo-cd-kyverno-best-practice-policies/)
- [[2023-02-21]] [Storing Secrets in HashiCorp Vault in Kubernetes - An Overview](https://prateeknandle.hashnode.dev/storing-secrets-in-hashicorp-vault-in-kubernetes-an-overview)

### Attacks & escapes
- [[2021-01-26]] [Bad Pods: Kubernetes Pod Privilege Escalation](https://labs.bishopfox.com/tech-blog/bad-pods-kubernetes-pod-privilege-escalation)
- [[2023-08-16]] [Kubernetes Exposed: One Yaml away from Disaster](https://blog.aquasec.com/kubernetes-exposed-one-yaml-away-from-disaster)
- [[2020-08-22]] [Using Kubelet Client to Attack the Kubernetes Cluster](https://securityboulevard.com/2020/08/using-kubelet-client-to-attack-the-kubernetes-cluster/)
- [[2026-01-31]] [Kubernetes Remote Code Execution Via Nodes/Proxy GET Permission](https://grahamhelton.com/blog/nodes-proxy-rce)
- [[2023-12-12]] [Breaking out of Docker via runC – Explaining CVE-2019-5736](https://unit42.paloaltonetworks.com/breaking-docker-via-runc-explaining-cve-2019-5736/)
- [[2022-03-06]] [New Linux Vulnerability CVE-2022-0492 Affecting Cgroups: Can Containers Escape?](https://unit42.paloaltonetworks.com/cve-2022-0492-cgroups/)
- [[2022-03-14]] [Escaping privileged containers for fun](https://pwning.systems/posts/escaping-containers-for-fun/)
- [[2023-12-16]] [A new method for container escape using file-based DirtyCred](https://starlabs.sg/blog/2023/07-a-new-method-for-container-escape-using-file-based-dirtycred/)
- [[2021-02-01]] [How We Escaped Docker in Azure Functions](https://www.intezer.com/blog/research/how-we-escaped-docker-in-azure-functions/)
- [[2022-05-09]] [Compromising Read-Only Containers with Fileless Malware](https://sysdig.com/blog/containers-read-only-fileless-malware/)
- [[2021-07-27]] [New Attacks on Kubernetes via Misconfigured Argo Workflows](https://www.intezer.com/blog/container-security/new-attacks-on-kubernetes-via-misconfigured-argo-workflows/)
- [[2026-09-07]] [Caught in the Octopus Trap: Unauthenticated RCE in Argo CD with CodeQL](https://www.synacktiv.com/en/publications/caught-in-the-octopus-trap-unauthenticated-rce-in-argo-cd-with-codeql)
- [[2025-11-02]] [CVE-2025-62725: From “docker compose ps” to System Compromise](https://www.imperva.com/blog/cve-2025-62725-from-docker-compose-ps-to-system-compromise/)
- [[2026-09-27]] [Containers Are No Longer a Security Boundary](https://depthfirst.com/research/containers-are-no-longer-safe)

### Incident response
- [[2023-04-17]] [Intro to forensics in the cloud: A container was compromised. What’s next?](https://www.wiz.io/blog/intro-to-forensics-in-the-cloud-a-container-was-compromised-whats-next)
- [[2022-03-02]] [Triaging A Malicious Docker Container](https://sysdig.com/blog/triaging-malicious-docker-container/)

## My notes
- 
