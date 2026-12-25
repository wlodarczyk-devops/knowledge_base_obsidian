---
type: topic
tags: [devops]
updated: 2026-12-26
---

# devops_Networking

Part of [[devops_Start Here]].

## Overview
Networking from the wire up: TCP/IP, DNS, HTTP/QUIC, SSH tunnels, VPNs (WireGuard/Tailscale), NAT and firewalls, plus how proxies get confused.

## ⭐ Start with these
- [[2026-03-27]] [Can it Resolve DOOM? Game Engine in 2,000 DNS Records](https://blog.rice.is/post/doom-over-dns/) — *a DOOM engine stored in about 2,000 DNS records*
- [[2021-03-07]] [Bitsquatting: DNS Hijacking without exploitatio](http://dinaburg.org/bitsquatting.html) — *bitsquatting: DNS hijacking caused by random bit flips in RAM*
- [[2022-06-08]] [How NAT traversal works](https://tailscale.com/blog/how-nat-traversal-works/) — *a classic explanation of how NAT traversal actually works*
- [[2026-01-25]] [What came first: the CNAME or the A record?](https://blog.cloudflare.com/cname-a-record-order-dns-standards/) — *what came first, the CNAME or the A record?*
- [[2026-01-11]] [Football, Power, and Censorship: How La Liga Broke the Spanish Internet](https://daniel.es/blog/cloudflare-vs-la-liga/) — *how football piracy blocking broke part of the Spanish internet*

## Sources
### Fundamentals & build-your-own
- [[2021-06-30]] [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/html//index.html)
- [[2022-07-24]] [Let's code a TCP/IP stack, 1: Ethernet & ARP](https://www.saminiir.com/lets-code-tcp-ip-stack-1-ethernet-arp/)
- [[2020-07-06]] [A guide to writing a DNS Server from scratch in Rust](https://github.com/EmilHernvall/dnsguide)
- [[2021-07-21]] [How do Mesh VPNs work? Writing my own VPN tool in Golang to find out](https://www.samlewis.me/2021/07/creating-mesh-vpn-tool-for-fun/)
- [[2022-06-08]] [How NAT traversal works](https://tailscale.com/blog/how-nat-traversal-works/)
- [[2022-07-28]] [When the window is not fully open, your TCP stack is doing more than you think](https://blog.cloudflare.com/when-the-window-is-not-fully-open-your-tcp-stack-is-doing-more-than-you-think/)
- [[2025-12-26]] [IPv4/IPv6 Packet Fragmentation: Detection & Reassembly](https://packetsmith.ca/ip_frag_reassembly/)
- [[2021-06-07]] [Life of an HTTP request in a Go server](https://eli.thegreenplace.net/2021/life-of-an-http-request-in-a-go-server/)

### Linux network stack
- [[2023-02-13]] [Queueing in the Linux Network Stack](https://www.coverfire.com/articles/queueing-in-the-linux-network-stack/)
- [[2022-09-16]] [Monitoring and Tuning the Linux Networking Stack: Sending Data](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-sending-data/)
- [[2022-12-30]] [Hidden firewall in Kernel](https://antonio-cooler.gitbook.io/coolervoid-tavern/hidden-firewall-in-kernel)
- [[2020-11-14]] [Iptables Essentials: Common Firewall Rules and Commands](https://github.com/trimstray/iptables-essentials)
- [[PagedOut_005.pdf#page=20|Misusing XDP to make a KV Store]] – bah · [[Paged Out 05]]
- [[PagedOut_002_beta2.pdf#page=39|NLINLINE: network configuration must be simple, inlined and via]] – Renzo (rd235) Davoli/V² team · [[Paged Out 02]]
- [[PagedOut_010.pdf#page=73|Syscall Sidequest: TCP Fast Open]] – 4n4s4zi · [[Paged Out 10]] — *TFO sends data in the SYN without calling connect(), which slips past syscall-based rules (Falco, AppArmor/SELinux)*

### DNS
- [[2026-04-28]] [It's Not Always DNS: Exploring How Name Resolution Works](https://cefboud.com/posts/dns-name-resolution-deep-dive-internals/)
- [[2026-01-25]] [What came first: the CNAME or the A record?](https://blog.cloudflare.com/cname-a-record-order-dns-standards/)
- [[2020-11-25]] [SAD DNS Explained](https://blog.cloudflare.com/sad-dns-explained/)
- [[2022-10-22]] [Melting the DNS Iceberg: Taking over your infrastructure Kaminsky style](https://sec-consult.com/blog/detail/melting-the-dns-iceberg-taking-over-your-infrastructure-kaminsky-style/)
- [[2021-03-07]] [Bitsquatting: DNS Hijacking without exploitatio](http://dinaburg.org/bitsquatting.html)
- [[2026-03-27]] [Can it Resolve DOOM? Game Engine in 2,000 DNS Records](https://blog.rice.is/post/doom-over-dns/)
- [[PagedOut_001_beta1.pdf#page=55|DNS Reflection done right]] – Srakai · [[Paged Out 01]]
- [[PagedOut_006.pdf#page=75|Mandela DNS]] – MMMMM & NFFAUAC · [[Paged Out 06]]
- [[PagedOut_003_beta1.pdf#page=17|Hosts file generator]] – Marcin Wdokowski · [[Paged Out 03]]

### HTTP, TLS & QUIC
- [[2021-02-11]] [Improving HTTP with structured header fields](https://www.fastly.com/blog/improve-http-structured-headers)
- [[2023-06-07]] [Investigating the impact of HTTP3 on network latency for search](https://dropbox.tech/frontend/investigating-the-impact-of-http3-on-network-latency-for-search)
- [[2024-04-06]] [Preventing Cross-Service UDP Loops in QUIC](https://bughunters.google.com/blog/5960150648750080/preventing-cross-service-udp-loops-in-quic)
- [[2020-10-18]] [A Pentester’s Guide to HTTP Request Smuggling](https://blog.cobalt.io/a-pentesters-guide-to-http-request-smuggling-8b7bf0db1f0)
- [[2023-10-03]] [Exploiting HTTP Parsers Inconsistencies](https://rafa.hashnode.dev/exploiting-http-parsers-inconsistencies)
- [[2021-03-05]] [Common Nginx misconfigurations that leave your web server open to attack](https://blog.detectify.com/2020/11/10/common-nginx-misconfigurations/)
- [[PagedOut_003_beta1.pdf#page=19|Confusing Defenders by Writing a TLS Handshake]] – Maxwell Harley · [[Paged Out 03]]
- [[PagedOut_003_beta1.pdf#page=20|TLS Decryption - Block% Speedrun]] – sunbather · [[Paged Out 03]]
- [[PagedOut_006.pdf#page=18|Bad Apple but it’s HTTP]] – Caio Lüders · [[Paged Out 06]]
- [[PagedOut_007.pdf#page=32|Look ma, no file_server!]] – Sunny · [[Paged Out 07]]
- [[PagedOut_008.pdf#page=39|How Does Your Browser Pause Downloads?]] – Xusheng Li · [[Paged Out 08]]
- [[PagedOut_008.pdf#page=40|NTP-over-HTTP]] – Michał Nazarewicz · [[Paged Out 08]]
- [[PagedOut_006.pdf#page=40|FTP Revelations: What You Didn’t Know About the File Transfer Protocol]] – Szymon Morawski · [[Paged Out 06]]

### SSH tunnels, VPNs & NAT
- [[2020-08-26]] [SSH Examples, Tips & Tunnels](https://hackertarget.com/ssh-examples-tunnels/)
- [[2023-01-04]] [A Visual Guide to SSH Tunnels: Local and Remote Port Forwardin](https://iximiuz.com/en/posts/ssh-tunnels/)
- [[2023-03-03]] [Forwarding Traffic Through SSH](https://www.blackhillsinfosec.com/forwarding-traffic-through-ssh/)
- [[2021-03-05]] [SSH and User-mode IP WireGuard](https://fly.io/blog/ssh-and-user-mode-ip-wireguard/)
- [[2023-08-12]] [WireGuard into a private LAN via CloudFlare Tunnels](https://iq.thc.org/wireguard-into-a-private-lan-via-cloudflare-tunnels)
- [[2021-11-22]] [Building WireGate: A WireGuard front to detect compromised keys](https://blog.thinkst.com/2021/11/building-wiregate-wireguard-front-to.html)
- [[PagedOut_008.pdf#page=41|TAILSCALE: easy open-source VPN]] – Fabio Carletti deuPassoDeTreia · [[Paged Out 08]]
- [[PagedOut_006.pdf#page=42|Playing LAN games via VPN]] – Vladyslav Tsilytskyi · [[Paged Out 06]]
- [[2024-05-11]] [TunnelVision (CVE-2024-3661): How Attackers Can Decloak Routing-Based VPNs For a Total VPN Leak](https://www.leviathansecurity.com/blog/tunnelvision)
- [[2021-02-01]] [NAT Slipstreaming v2.0: New Attack Variant Can Expose All Internal Network Devices to The Internet](https://www.armis.com/resources/iot-security-blog/nat-slipstreaming-v2-0-new-attack-variant-can-expose-all-internal-network-devices-to-the-internet/)
- [[2020-09-26]] [A fast reverse proxy to help you expose a local server behind a NAT or firewall to the internet](https://github.com/fatedier/frp)
- [[2020-11-10]] [Global Socket - Moving data from here to there. Securely, Fast and trough NAT/Firewalls](https://github.com/hackerschoice/gsocket)

### IPv6
- [[2021-05-06]] [IPv6 Security Best Practices](https://theinternetprotocolblog.wordpress.com/2020/11/28/ipv6-security-best-practices/)
- [[2023-07-13]] [Linux IPv6 "Route of Death" 0day](https://www.interruptlabs.co.uk/articles/linux-ipv6-route-of-death)

### Tools
- [[PagedOut_003_beta1.pdf#page=15|Writing your first Nmap script]] – Hussein Muhaisen · [[Paged Out 03]]
- [[2021-04-15]] [httpx is a fast and multi-purpose HTTP toolkit](https://github.com/projectdiscovery/httpx)
- [[2021-04-17]] [dnsx is a fast and multi-purpose DNS toolkit](https://github.com/projectdiscovery/dnsx)
- [[2022-08-07]] [speedbump - TCP proxy with variable latency](https://github.com/kffl/speedbump)
- [[2020-08-22]] [Wireshark Tutorial: Decrypting HTTPS Traffic](https://unit42.paloaltonetworks.com/wireshark-tutorial-decrypting-https-traffic/)
- [[PagedOut_006.pdf#page=39|ASN Check]] – Miloslav Homer · [[Paged Out 06]]
- [[PagedOut_003_beta1.pdf#page=18|Hyperscaling CVD on the IPv4-Space]] – Max van der Horst · [[Paged Out 03]]
- [[2022-08-13]] [From Oscilloscope to Wireshark: A UDP Story](https://www.mattkeeter.com/blog/2022-08-11-udp/)

### Stories
- [[2026-01-11]] [Football, Power, and Censorship: How La Liga Broke the Spanish Internet](https://daniel.es/blog/cloudflare-vs-la-liga/)
- [[2025-10-29]] [A Story About Bypassing Air Canada's In-flight Network Restrictions](https://ramsayleung.github.io/en/post/2025/a_story_about_bypassing_air_canadas_in-flight_network_restrictions/)
- [[2025-08-08]] [Exposing and Circumventing SNI-based QUIC Censorship of the Great Firewall of China](https://gfw.report/publications/usenixsecurity25/en/)
- [[PagedOut_001_beta1.pdf#page=19|Let Your Server Anwser the Phone]] – Cleverpony · [[Paged Out 01]]

## My notes
- 
