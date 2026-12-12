![Awesome SASE & Zero Trust Security](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-SASE-Zero-Trust-Security

## 🌐 Top SASE & Zero Trust Security Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Secure Access Service Edge (SASE), Zero Trust Network Access (ZTNA), WireGuard Mesh Overlays, Identity-Aware Proxies (IAP), Workload Identity (SPIFFE) & Microsegmentation*  

**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SASE & Zero Trust Security**. These platforms replace legacy perimeter VPNs and castle-and-moat firewalls with continuous identity- and device-context verification—combining Zero Trust Network Access (ZTNA), Secure Web Gateways (SWG), SD-WAN, identity-aware proxies, and cryptographic workload identity.

**Examples** include Cloudflare One, Zscaler Zero Trust Exchange, Palo Alto Prisma Access, Netskope, Cato Networks, Cisco Secure Access, Twingate, Tailscale, Check Point Harmony SASE, and HPE Aruba Networking SSE.

**Open-source emphasis**: This section is heavily expanded with major active projects for open-source ZTNA & WireGuard mesh platforms, programmable zero-trust overlay fabrics, identity-aware HTTP/SSH/Kubernetes proxies, eBPF microsegmentation engines, and SPIFFE/SPIRE workload identity — ideal for security architects, network engineers, DevSecOps teams, and sysadmins.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **SASE** market is estimated at **$12.2B–$15.5B in 2026** (growing at **20%–27% CAGR**), while the broader **Zero Trust Security** market is valued at **$48.5B–$49.4B in 2026** (**15%–17% CAGR**). The SASE segment is **moderately concentrated** around integrated platform leaders (Cisco, Palo Alto Networks, Zscaler, Cloudflare), whereas the wider Zero Trust ecosystem remains **fragmented** across specialized IAM, PAM, microsegmentation, and open-source mesh vendors.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco Secure Access (Umbrella & Duo)](https://cisco.com)** | Cloud-delivered SSE solution uniting DNS-layer security, Secure Web Gateway, ZTNA, and Duo continuous device-posture verification. | **$63.3B** (FY2026 revenue) | **~$2/user/month** (Umbrella DNS entry; Secure Access quoted per user, 50-user min) | **14-day free trial** (corporate domain required, extendable via sales) |
| **[HPE Aruba Networking SSE (formerly Axis Security)](https://arubanetworks.com)** | Cloud-native Security Service Edge platform delivering agentless and client-based ZTNA, SWG, CASB, and Digital Experience Monitoring. | **$46.7B** (HPE FY2026 revenue) | **~$120/user/year** (Foundation tier, 1–999 users) | **30-day evaluation** (via HPE GreenLake / partner with designated trial user cap) |
| **[Palo Alto Networks Prisma Access](https://paloaltonetworks.com)** | Unified cloud-delivered SASE platform combining ZTNA 2.0, Cloud SWG, CASB, Firewall-as-a-Service, and Prisma SD-WAN with continuous trust verification. | **$11.5B** (FY2026 revenue) | **~$110/user/year** (SWG Edition; ZTNA ~$120/user/yr, Enterprise ~$175/user/yr) | **30-day guided PoC** (sales/partner-provisioned, limited to designated test users) |
| **[Zscaler Zero Trust Exchange](https://zscaler.com)** | Cloud-native security platform connecting users, devices, and workloads directly to applications over zero-trust tunnels (ZPA) and inline security inspection (ZIA). | **$3.35B** (FY2026 revenue) | **$72/user/year** (ZIA Essentials; ZPA starts ~$140/user/year) | **30-day guided PoC** (sales/partner-provisioned, requires seat threshold & org validation) |
| **[Check Point Harmony SASE (formerly Perimeter 81)](https://checkpoint.com)** | Hybrid SASE platform combining identity-centric ZTNA, Firewall-as-a-Service, SD-WAN, and full-mesh private networking. | **$2.76B** (Check Point TTM/FY2026 revenue) | **$8/user/month** (billed annually, 5-seat minimum) | **7–30 day admin eval / 30-day money-back guarantee** (sales-assisted PoC for core SASE) |
| **[Cloudflare One (Zero Trust & SASE)](https://cloudflare.com)** | Cloud-native SASE platform converging ZTNA (Cloudflare Access), Secure Web Gateway (Gateway), Magic WAN, DLP, and Remote Browser Isolation on Cloudflare's global Anycast network. | **$2.73B** (FY2026 run-rate; $2.17B FY2025) | **$7/user/month** (Pay-as-you-go plan) | **Free forever up to 50 users** ($0, hard cap at 50 users) |
| **[Netskope Intelligent SSE](https://netskope.com)** | Security Service Edge platform uniting Private Access (ZTNA), Next-Gen SWG, CASB, and inline DLP with granular visibility into SaaS and generative AI traffic. | **$709M** (FY2026 revenue; ~$14.3B market cap) | **$50/user/year** (NG-SWG Professional; 100-user minimum) | **30-day guided PoC** (sales/AWS Marketplace-provisioned, scoped by sales engineer) |
| **[Cato Networks (Cato SASE Cloud)](https://catonetworks.com)** | Single-pass cloud SASE architecture converging global private backbone SD-WAN, ZTNA, FWaaS, SWG, and IPS in a unified cloud management plane. | **$415M+ ARR** (mid-2026; $4.8B+ valuation) | **$20/user/month** (remote access/ZTNA, plus per-socket site licensing) | **Sales-assisted PoC** (time-bound guided evaluation via sales engineers; no self-serve trial) |
| **[Tailscale](https://tailscale.com)** | Zero-config WireGuard mesh VPN and ZTNA platform integrating corporate SSO, ACL policies, Tailscale SSH, and NAT traversal across devices and clouds. | **$40M+ ARR** ($1.5B valuation) | **$8/user/month** (Standard plan) | **Free forever up to 6 users** (unlimited user devices, 50 tagged resources, 3 ACL groups) |
| **[Twingate](https://twingate.com)** | Modern, lightweight Zero Trust Network Access (ZTNA) platform replacing corporate VPNs with identity-first split tunneling, device posture checks, and zero open inbound ports. | **~$12M–$25M+ ARR** (est.; ~$67M raised) | **$5/user/month** (Teams plan) | **Free forever up to 5 users** (Starter plan) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Headscale (`juanfont/headscale`)](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Open-source, self-hosted implementation of the Tailscale control server enabling organizations to run private WireGuard mesh ZTNA networks under full self-hosted control.

- **[Tailscale (`tailscale/tailscale`)](https://github.com/tailscale/tailscale)** [![GitHub_Stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  Open-source WireGuard-based mesh VPN client and node agent powering zero-config peer-to-peer connectivity, NAT traversal, and identity-aware ACLs.

- **[Istio (`istio/istio`)](https://github.com/istio/istio)** [![GitHub_Stars](https://img.shields.io/github/stars/istio/istio?style=social&color=white)](https://github.com/istio/istio/stargazers)  
  Industry-standard CNCF open-source service mesh providing automatic mutual TLS (mTLS), SPIFFE workload identities, and zero-trust authorization policies between microservices.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise open-source Identity and Access Management (IAM) solution delivering centralized SSO, OIDC/SAML, and MFA for zero-trust architectures.

- **[NetBird (`netbirdio/netbird`)](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Open-source zero-trust peer-to-peer overlay network and ZTNA platform combining WireGuard encryption with centralized ACLs, SSO/MFA, device posture checks, and NAT traversal.

- **[Authelia (`authelia/authelia`)](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Lightweight, high-performance open-source authentication and authorization server adding 2FA/WebAuthn and fine-grained access rules to reverse proxies (Traefik, NGINX, Caddy).

- **[wg-easy (`wg-easy/wg-easy`)](https://github.com/wg-easy/wg-easy)** [![GitHub_Stars](https://img.shields.io/github/stars/wg-easy/wg-easy?style=social&color=white)](https://github.com/wg-easy/wg-easy/stargazers)  
  All-in-one Dockerized WireGuard VPN server and modern web UI for rapid, self-hosted encrypted remote access.

- **[authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible open-source Identity Provider delivering centralized SSO, phishing-resistant Passkeys/WebAuthn MFA, and dynamic policy evaluation for zero-trust architectures.

- **[Cilium (`cilium/cilium`)](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  CNCF graduated eBPF-based networking, observability, and security fabric enforcing identity-aware Layer 3–7 microsegmentation and transparent mTLS across Kubernetes workloads.

- **[Pangolin (`fosrl/pangolin`)](https://github.com/fosrl/pangolin)** [![GitHub_Stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white)](https://github.com/fosrl/pangolin/stargazers)  
  Self-hosted tunneled reverse proxy with identity and access control (open-source Cloudflare Tunnel / Access alternative).

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source zero-trust infrastructure access platform uniting SSH, Kubernetes, database, Windows RDP, and internal web access with short-lived certificates and session recording.

- **[Nebula (`slackhq/nebula`)](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  Scalable open-source overlay networking tool created at Slack featuring mutual cryptographic certificate authentication, decentralized peer discovery, and embedded firewall rules.

- **[ZeroTier (`zerotier/ZeroTierOne`)](https://github.com/zerotier/ZeroTierOne)** [![GitHub_Stars](https://img.shields.io/github/stars/zerotier/ZeroTierOne?style=social&color=white)](https://github.com/zerotier/ZeroTierOne/stargazers)  
  Open-source global virtual Ethernet switch and encrypted P2P networking engine supporting software-defined rules, multipath routing, and self-hosted controllers.

- **[cloudflared (`cloudflare/cloudflared`)](https://github.com/cloudflare/cloudflared)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=social&color=white)](https://github.com/cloudflare/cloudflared/stargazers)  
  Open-source Cloudflare Tunnel daemon establishing outbound-only encrypted connections from private infrastructure to edge networks without open inbound ports.

- **[OAuth2 Proxy (`oauth2-proxy/oauth2-proxy`)](https://github.com/oauth2-proxy/oauth2-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social&color=white)](https://github.com/oauth2-proxy/oauth2-proxy/stargazers)  
  Ubiquitous open-source reverse proxy providing OAuth2/OIDC authentication in front of internal dashboards and services that lack native SSO.

- **[Open Policy Agent / OPA (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated general-purpose Policy-as-Code engine powering context-aware zero-trust authorization decisions across APIs, proxies, and infrastructure.

- **[Netmaker (`gravitl/netmaker`)](https://github.com/gravitl/netmaker)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitl/netmaker?style=social&color=white)](https://github.com/gravitl/netmaker/stargazers)  
  High-speed open-source WireGuard automation and virtual networking platform connecting multi-cloud VPCs, data centers, Kubernetes clusters, and remote users.

- **[Linkerd (`linkerd/linkerd2`)](https://github.com/linkerd/linkerd2)** [![GitHub_Stars](https://img.shields.io/github/stars/linkerd/linkerd2?style=social&color=white)](https://github.com/linkerd/linkerd2/stargazers)  
  Ultralight CNCF graduated Kubernetes service mesh providing zero-config mutual TLS (mTLS), identity-based authorization, and telemetry.

- **[Firezone (`firezone/firezone`)](https://github.com/firezone/firezone)** [![GitHub_Stars](https://img.shields.io/github/stars/firezone/firezone?style=social&color=white)](https://github.com/firezone/firezone/stargazers)  
  Open-source zero-trust access platform built on WireGuard and Rust offering granular resource-level policies, identity provider sync (OIDC/SAML), and split tunneling.

- **[Step-CA (`smallstep/certificates`)](https://github.com/smallstep/certificates)** [![GitHub_Stars](https://img.shields.io/github/stars/smallstep/certificates?style=social&color=white)](https://github.com/smallstep/certificates/stargazers)  
  Modern open-source private Certificate Authority (CA) automating short-lived X.509 and SSH certificates for zero-trust mTLS, devices, and engineers.

- **[Innernet (`tonarino/innernet`)](https://github.com/tonarino/innernet)** [![GitHub_Stars](https://img.shields.io/github/stars/tonarino/innernet?style=social&color=white)](https://github.com/tonarino/innernet/stargazers)  
  Private zero-trust network system built on WireGuard using CIDR-based access control lists inspired by classic IP networking.

- **[Pomerium (`pomerium/pomerium`)](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Leading open-source identity-aware access proxy (Cloudflare Access / BeyondCorp alternative) enforcing continuous identity and device-context authorization for internal web apps.

- **[OPNsense (`opnsense/core`)](https://github.com/opnsense/core)** [![GitHub_Stars](https://img.shields.io/github/stars/opnsense/core?style=social&color=white)](https://github.com/opnsense/core/stargazers)  
  Hardened open-source firewall and routing platform combining WireGuard/IPsec, Squid forward proxy, Unbound DNS filtering, and Suricata IPS for branch SASE edges.

- **[OpenZiti (`openziti/ziti`)](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Comprehensive open-source zero-trust overlay network and programmable smart-routing fabric providing dark-service connectivity with zero open inbound firewall ports and embedded SDKs.

- **[Boundary (`hashicorp/boundary`)](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based Privileged Access Management (PAM) gateway automating dynamic host/service access and credential brokering without exposing network perimeters.

- **[Defguard (`DefGuard/defguard`)](https://github.com/DefGuard/defguard)** [![GitHub_Stars](https://img.shields.io/github/stars/DefGuard/defguard?style=social&color=white)](https://github.com/DefGuard/defguard/stargazers)  
  Open-source enterprise WireGuard VPN written in Rust featuring built-in 2FA/MFA, SSO, and YubiKey provisioning.

- **[SPIFFE & SPIRE (`spiffe/spire`)](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  CNCF graduated open-source workload identity framework automatically issuing short-lived cryptographic X.509 and JWT SVIDs for zero-trust service-to-service mTLS.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-SASE-Zero-Trust-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-SASE-Zero-Trust-Security&type=date&legend=top-left)

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry with factual descriptions and official links.
3. Open a Pull Request!

## 💖 Support

Thank you for visiting **Awesome-SASE-Zero-Trust-Security**! If you find this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your team
- 📢 **Share** it with your network
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

This list is for informational and educational purposes only. Pricing, free tier limits, and company metrics are based on publicly available data and may change over time.
