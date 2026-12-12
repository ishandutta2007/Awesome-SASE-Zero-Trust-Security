# Awesome-SASE-Zero-Trust-Security

# Top SASE & Zero Trust Security Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Secure Access Service Edge (SASE), Zero Trust Network Access (ZTNA), WireGuard Mesh Overlays, Identity-Aware Proxies (IAP), Workload Identity (SPIFFE) & Microsegmentation*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SASE & Zero Trust Security**. These platforms replace legacy perimeter VPNs and castle-and-moat firewalls with continuous identity- and device-context verification—combining Zero Trust Network Access (ZTNA), Secure Web Gateways (SWG), SD-WAN, identity-aware proxies, and cryptographic workload identity.

**Examples** include Cloudflare One, Zscaler Zero Trust Exchange, Palo Alto Prisma Access, Netskope, Cato Networks, Cisco Umbrella, Twingate, Tailscale, Perimeter 81 (Check Point Harmony SASE), and Axis Security (HPE Aruba SSE) (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source ZTNA & WireGuard mesh platforms, programmable zero-trust overlay fabrics, identity-aware HTTP/SSH/Kubernetes proxies, eBPF microsegmentation engines, and SPIFFE/SPIRE workload identity — ideal for security architects, network engineers, DevSecOps teams, and sysadmins.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare One (Zero Trust & SASE)](https://cloudflare.com)**  
  Cloud-native SASE platform converging ZTNA (Cloudflare Access), Secure Web Gateway (Gateway), Magic WAN, DLP, and Remote Browser Isolation on Cloudflare's global Anycast network.

- **[Zscaler Zero Trust Exchange](https://zscaler.com)**  
  Cloud-native security platform connecting users, devices, and workloads directly to applications over zero-trust tunnels (ZPA) and inline security inspection (ZIA).

- **[Palo Alto Networks Prisma Access](https://paloaltonetworks.com)**  
  Unified cloud-delivered SASE platform combining ZTNA 2.0, Cloud SWG, CASB, Firewall-as-a-Service, and Prisma SD-WAN with continuous trust verification.

- **[Netskope Intelligent SSE](https://netskope.com)**  
  Security Service Edge platform uniting Private Access (ZTNA), Next-Gen SWG, CASB, and inline DLP with granular visibility into SaaS and generative AI traffic.

- **[Cato Networks (Cato SASE Cloud)](https://catonetworks.com)**  
  Single-pass cloud SASE architecture converging global private backbone SD-WAN, ZTNA, FWaaS, SWG, and IPS in a unified cloud management plane.

- **[Cisco Secure Access (Umbrella & Duo)](https://cisco.com)**  
  Cloud-delivered SSE solution uniting DNS-layer security, Secure Web Gateway, ZTNA, and Duo continuous device-posture verification.

- **[Twingate](https://twingate.com)**  
  Modern, lightweight Zero Trust Network Access (ZTNA) platform replacing corporate VPNs with identity-first split tunneling, device posture checks, and zero open inbound ports.

- **[Tailscale](https://tailscale.com)**  
  Zero-config WireGuard mesh VPN and ZTNA platform integrating corporate SSO, ACL policies, Tailscale SSH, and NAT traversal across devices and clouds.

- **[Check Point Harmony SASE (formerly Perimeter 81)](https://checkpoint.com)**  
  Hybrid SASE platform combining identity-centric ZTNA, Firewall-as-a-Service, SD-WAN, and full-mesh private networking.

- **[HPE Aruba Networking SSE (formerly Axis Security)](https://arubanetworks.com)**  
  Cloud-native Security Service Edge platform delivering agentless and client-based ZTNA, SWG, CASB, and Digital Experience Monitoring.

## Open-Source GitHub Projects

- **[OpenZiti (`openziti/ziti`)](https://github.com)**  
  Comprehensive open-source zero-trust overlay network and programmable smart-routing fabric providing dark-service connectivity with zero open inbound firewall ports and embedded SDKs.

- **[NetBird (`netbirdio/netbird`)](https://github.com)**  
  Open-source zero-trust peer-to-peer overlay network and ZTNA platform combining WireGuard encryption with centralized ACLs, SSO/MFA, device posture checks, and NAT traversal.

- **[Headscale (`juanfont/headscale`)](https://github.com)**  
  Open-source, self-hosted implementation of the Tailscale control server enabling organizations to run private WireGuard mesh ZTNA networks under full self-hosted control.

- **[Firezone (`firezone/firezone`)](https://github.com)**  
  Open-source zero-trust access platform built on WireGuard and Rust offering granular resource-level policies, identity provider sync (OIDC/SAML), and split tunneling.

- **[Netmaker (`gravitl/netmaker`)](https://github.com)**  
  High-speed open-source WireGuard automation and virtual networking platform connecting multi-cloud VPCs, data centers, Kubernetes clusters, and remote users.

- **[Nebula (`slackhq/nebula`)](https://github.com)**  
  Scalable open-source overlay networking tool created at Slack featuring mutual cryptographic certificate authentication, decentralized peer discovery, and embedded firewall rules.

- **[ZeroTier (`zerotier/ZeroTierOne`)](https://github.com)**  
  Open-source global virtual Ethernet switch and encrypted P2P networking engine supporting software-defined rules, multipath routing, and self-hosted controllers.

- **[Pomerium (`pomerium/pomerium`)](https://github.com)**  
  Leading open-source identity-aware access proxy (Cloudflare Access / BeyondCorp alternative) enforcing continuous identity and device-context authorization for internal web apps.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com)**  
  Open-source zero-trust infrastructure access platform uniting SSH, Kubernetes, database, Windows RDP, and internal web access with short-lived certificates and session recording.

- **[Authelia (`authelia/authelia`)](https://github.com)**  
  Lightweight, high-performance open-source authentication and authorization server adding 2FA/WebAuthn and fine-grained access rules to reverse proxies (Traefik, NGINX, Caddy).

- **[OAuth2 Proxy (`oauth2-proxy/oauth2-proxy`)](https://github.com)**  
  Ubiquitous open-source reverse proxy providing OAuth2/OIDC authentication in front of internal dashboards and services that lack native SSO.

- **[Boundary (`hashicorp/boundary`)](https://github.com)**  
  Open-source identity-based Privileged Access Management (PAM) gateway automating dynamic host/service access and credential brokering without exposing network perimeters.

- **[SPIFFE & SPIRE (`spiffe/spire`)](https://github.com)**  
  CNCF graduated open-source workload identity framework automatically issuing short-lived cryptographic X.509 and JWT SVIDs for zero-trust service-to-service mTLS.

- **[Cilium (`cilium/cilium`)](https://github.com)**  
  CNCF graduated eBPF-based networking, observability, and security fabric enforcing identity-aware Layer 3–7 microsegmentation and transparent mTLS across Kubernetes workloads.

- **[Istio (`istio/istio`) & Linkerd (`linkerd/linkerd2`)](https://github.com)**  
  Industry-standard CNCF open-source service meshes providing automatic mutual TLS (mTLS), SPIFFE workload identities, and zero-trust authorization policies between microservices.

- **[Keycloak (`keycloak/keycloak`) & authentik (`goauthentik/authentik`)](https://github.com)**  
  Enterprise open-source Identity Providers delivering centralized SSO, phishing-resistant Passkeys/WebAuthn MFA, and dynamic policy evaluation for zero-trust architectures.

- **[Open Policy Agent / OPA (`open-policy-agent/opa`)](https://github.com)**  
  CNCF graduated general-purpose Policy-as-Code engine powering context-aware zero-trust authorization decisions across APIs, proxies, and infrastructure.

- **[Step-CA (`smallstep/certificates`)](https://github.com)**  
  Modern open-source private Certificate Authority (CA) automating short-lived X.509 and SSH certificates for zero-trust mTLS, devices, and engineers.

- **[WireGuard (`WireGuard`)](https://github.com)**  
  Foundational, high-speed, cryptographically modern VPN tunnel protocol integrated into the Linux kernel that powers modern zero-trust mesh overlays.

- **[OPNsense (`opnsense/core`)](https://github.com)**  
  Hardened open-source firewall and routing platform combining WireGuard/IPsec, Squid forward proxy, Unbound DNS filtering, and Suricata IPS for branch SASE edges.

### Additional Strong Open-Source Options

- **[Defguard (`DefGuard/defguard`)](https://github.com)** for an open-source enterprise WireGuard VPN written in Rust featuring built-in 2FA/MFA, SSO, and YubiKey provisioning.
- **[Innernet (`tonarino/innernet`)](https://github.com)** for a private zero-trust network system built on WireGuard using CIDR-based access control lists inspired by classic IP networking.
- **[Pangolin (`fosrl/pangolin`)](https://github.com)** for a self-hosted tunneled reverse proxy with identity and access control (Cloudflare Tunnel / Access alternative).
