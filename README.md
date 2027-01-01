# Awesome-Zero-Trust-Security-Exchange

# Top Zero Trust Security Exchange Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on SASE Platforms, SSE Convergence & Self-Hosted Zero Trust Overlays*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Security Exchange**. These platforms converge networking and security into a single cloud-delivered control plane—enforcing identity-aware access, inspecting traffic once, and eliminating implicit trust based on network location—so users, devices, and workloads reach applications without VPNs or flat networks.

**Examples** include Zscaler Zero Trust Exchange, Cloudflare One, Palo Alto Prisma SASE, Netskope One, Cato Networks, Cisco Secure Access, Akamai Guardicore, Forcepoint ONE, Versa SASE, Tailscale, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the overlay and identity-aware proxy layers**, though **global private backbones and managed SASE convergence remain commercial**. **OpenZiti** is the most complete open-source zero-trust networking platform—cryptographic identity for every participant, "dark services" that never listen publicly, and three deployment models (network, host, embedded SDK) under Apache 2.0 . **Tailscale** provides WireGuard-based mesh networking with identity-provider authentication and granular ACLs—free for personal use, with Standard at **$8/user/month** and Premium at **$18/user/month** . The gap versus SaaS is **global PoP distribution and converged SSE/SD-WAN**—Zscaler operates **160+ data centers** with isolated control, data, and logging planes , Cato runs **85+ PoPs** on its Neural Edge , and Cloudflare's anycast spans **340 cities in 130 countries** .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Zscaler Zero Trust Exchange](https://www.zscaler.com/)**  
  **The largest in-line cloud security platform**—**160+ data centers** with **fully isolated control, data, and logging planes** so sensitive data never leaves its required jurisdiction . **Digital sovereignty**: dedicated US and European control planes, logging planes in six countries, and in-region SSL inspection and malware analysis—decrypted traffic is inspected locally and files never leave the jurisdiction . **Zero Trust Everywhere**: extends segmentation to branches (Zero Trust Branch), cloud workloads (Zero Trust Gateway, host-based Microsegmentation), and B2B partner collaboration (B2B Exchange) . **Best for**: enterprises needing global scale with strict data residency—accepting that Zscaler owns and operates its own cloud, which is the basis for its resilience claims .

- **[Cloudflare One](https://www.cloudflare.com/zero-trust/)**  
  **SASE platform with a genuinely free tier**—**Free plan: 50 users, $0 forever** . **Anycast network**: **340 cities in 130 countries**, **590 Tbps** edge capacity, **13,000 interconnects** . **Single-pass inspection** for L3–L7 traffic at the data center closest to the source—no backhauling . **Access controls**: identity-based context from IdP groups, geolocation, device posture, session duration; **Remote Browser Isolation** natively integrated; **SSH command logging** with full replay . **Logging**: block policy decisions stored for a week, authentication logs for 6 months; **PII excluded by default** . **Best for**: teams under 50 users wanting enterprise-grade Zero Trust at zero cost—accepting that advanced DLP profiles and custom datasets require Contract plans .

- **[Palo Alto Prisma SASE](https://www.paloaltonetworks.com/prisma/sase)**  
  **Converged Prisma Access + Prisma SD-WAN**—unified SASE Site License bundles SD-WAN and branch security for up to two redundant ION devices per site . **Five site tiers**: Very Small (25 Mbps) through X-Large (2.5 Gbps) . **Three Prisma Access editions**: **SWG** (Secure Internet), **ZTNA** (Secure Private Apps), and **Enterprise** (Secure All Apps) . **User feedback**: "strong security and networking in one platform" and "flexible platform offers global reach" are common praises; **"high pricing"** and **"roll-out can be complex"** are common criticisms . **Best for**: enterprises wanting SD-WAN and security under one branch license—accepting implementation complexity and higher cost .

- **[Netskope One](https://www.netskope.com/)**  
  **Data-centric SSE with next-gen SD-WAN**—**Zero Trust Engine** continuously gathers risk telemetry for real-time context; **NewEdge private cloud** covers **75+ regions** with **99.999% uptime** . **Security services**: SWG, CASB, ZTNA, FWaaS, and DLP/CASB as the "center of gravity" . **Performance SLAs**: **10ms latency** for unencrypted traffic, **50ms** for encrypted traffic inspection . **Free trial**: up to **500 users for 3 months** with a Netskope resource for setup . **Pricing benchmark**: **~$12–$18/user/month** for Netskope One, scaling with DLP/CASB scope, isolation seats, and NewEdge egress . **Best for**: organizations where data protection (who touched it, what left, where it sits) is the board's #1 concern .

- **[Cato Networks](https://www.catonetworks.com/)**  
  **AI-native SASE platform with modular adoption**—adopt **AI Security, SD-WAN, SSE, and Universal ZTNA** in any combination, each module standing on its own as an enterprise-grade solution . **Converged foundation**: single management console, single policy framework, single data lake—modules compound value when added . **Neural Edge**: GPU-powered global private backbone spanning **85+ PoPs**, **99.999% uptime SLA** . **Named a Leader in the 2025 Gartner Magic Quadrant for SASE Platforms** for the second consecutive year . **Pricing**: user-based and site-bandwidth pricing; licenses deployable gradually during the first 12 months with flexible consumption for bursts . **Best for**: organizations wanting to start with one capability and expand without reintroducing complexity—accepting that "modular adoption" is a positioning claim, not a technical guarantee of zero integration effort .

- **[Cisco Secure Access](https://www.cisco.com/)**  
  **Converged cloud security with three primary tiers**—**Essentials**, **Advantage**, and **DNS Defense** . **Essentials** covers **Secure Internet Access (SIA)** and **Secure Private Access (SPA)** in a single subscription and unified dashboard . **Capabilities**: ZTNA and VPNaaS for managed/unmanaged devices with posture assessment; SWG with URL/content filtering and advanced app controls; CASB with cloud app discovery, risk scoring, and SaaS tenant controls; malware analytics (sandbox, **500 samples/day**) . **Experience Insights** powered by Cisco ThousandEyes provides digital experience monitoring . **Add-ons**: DLP, Investigate Console, Remote Browser Advanced, RBI Risky, Threat Defense (L7/IPS) . **Best for**: Cisco-centric organizations wanting ZTNA, SWG, and CASB in one subscription—accepting that RBI Risky moved from SIA Essentials to a paid add-on .

- **[Akamai Guardicore Platform](https://www.akamai.com/)**  
  **Unified Zero Trust platform**—combines **Guardicore Segmentation** (granular software-defined microsegmentation, ransomware defense), **Enterprise Application Access** (identity and context-based app access), **Secure Internet Access Enterprise** (data exfiltration, malware, ransomware, phishing blocking), and **Akamai MFA** (FIDO2 anti-phishing) . **Beyond ZTNA**: ZTNA handles north-south remote access; Guardicore protects **east-west internal traffic** through microsegmentation—preventing lateral movement and ransomware . **DNS firewall** and intuitive management tools protect both legacy and cloud systems . **Best for**: organizations needing east-west microsegmentation alongside ZTNA—accepting that Akamai's Zero Trust story is segmentation-first, not SASE-converged-first .

- **[Forcepoint ONE](https://www.forcepoint.com/)**  
  **SSE platform minus the networking baggage**—consolidates **ZTNA, SWG, Remote Browser Isolation, and CASB** into a single product . **Additional capabilities**: content disarm and reconstruction, advanced threat protection, and data-loss prevention . **Delivery**: **300+ global points of presence** running on AWS infrastructure . **Pricing**: annual, per-user subscription with options for web, cloud, and private app security . **Best for**: organizations wanting SSE security without SD-WAN—accepting that Forcepoint One is explicitly **not SASE**—it is the security half of the equation .

- **[Versa SASE](https://versa-networks.com/)**  
  **Sovereign SASE with consumption-based pricing**—deployed on the **customer's own infrastructure**, checking three boxes: simplified regulatory compliance, full control over data residency and network flows, and optimized costs . **Success-based pricing**: small right-to-use fee per gateway instance, then **pay-per-service on a per-tenant basis** based on actual usage . **Multi-tenant model**: one tenant may need only SD-WAN; another may need full security stack plus remote user protection and strict data sovereignty—each priced to actual usage . **Best for**: service providers and enterprises with distinct user groups needing sovereign SASE without heavy upfront investment—accepting that "sovereign" means you operate the infrastructure .

- **[Tailscale](https://tailscale.com/)**  
  **WireGuard-based mesh networking with identity-provider authentication**—free for personal use, **Standard $8/user/month**, **Premium $18/user/month**, Enterprise custom . **Capabilities**: route traffic to SaaS applications (GitHub, Stripe, Salesforce) and internal apps with dynamic IPs via **App Connectors**; route and control Kubernetes traffic with the **Kubernetes Operator**; **device posture**, management, and approvals for continuous protection; granular grants and ACLs for least-privilege access . **Forrester TEI study**: **213% ROI over 3 years**, **$1.2M infrastructure savings**, **<6 months payback**, **70% lower breach exposure** . **Best for**: teams wanting secure connectivity without a full SASE platform—accepting that Tailscale is a mesh overlay, not a converged SSE/SD-WAN replacement .

## Open-Source GitHub Projects

- **[OpenZiti](https://github.com/openziti/ziti)**  
  **Open-source zero-trust networking platform** (Apache 2.0)—makes network services **invisible to unauthorized users** . **Identity for everything**: cryptographic identity for users, services, devices, and non-human workloads—**not IP-based** . **No VPNs or open ports**: connections route through the overlay; no VPN clients, no inbound firewall rules, no exposed ports . **Three deployment models**: **Network Access** (edge router at network boundary), **Host Access** (tunneler on same host as service), and **Embedded SDK** (strongest zero-trust—app holds its own identity) . **Policy-driven access**: fine-grained, identity-based policies; access can be **revoked in real time**, closing active connections . **Fully self-hostable**: run the entire platform on your infrastructure—no vendor dependencies . **Best for**: teams wanting a fully open-source zero-trust overlay for brownfield and greenfield applications—accepting that you operate the controller, routers, and identity management yourself .

### Additional Strong Open-Source Options

- **Pomerium** — Identity-aware reverse proxy providing clientless access to internal web apps—per-request authorization against OIDC/SAML. **Best for**: teams wanting zero-trust access to HTTP applications without a full SASE platform.
- **Authelia** — Open-source authentication and authorization server with FIDO2 WebAuthn and OpenID Connect—companion for reverse proxies like Traefik and Caddy. **Best for**: teams building a self-hosted zero-trust stack around existing proxies.
- **Headscale** — Self-hosted implementation of the Tailscale control server—enables WireGuard mesh with ACLs without Tailscale's hosted coordination plane. **Best for**: teams wanting Tailscale-compatible mesh networking on their own infrastructure.

**Frameworks for building custom systems**: For **fully self-hosted zero-trust networking with cryptographic identity for every participant**, **OpenZiti** provides "dark services" that never listen publicly, three deployment models, and real-time policy revocation—all under Apache 2.0 . For **WireGuard-based mesh with identity-provider authentication**, **Tailscale** offers a free personal tier and **$8/user/month** Standard—backed by a Forrester TEI study showing **213% ROI** . For **clientless access to HTTP applications**, **Pomerium** provides per-request OIDC/SAML authorization. **No open-source project matches Zscaler's 160+ data centers with isolated control/data/logging planes** , **Cloudflare's 340-city anycast with 590 Tbps capacity** , or **Cato's 85+ PoP Neural Edge with 99.999% SLA** —those are commercial private backbone capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **SASE vs. SSE vs. Zero Trust overlay are distinct layers**: **Zscaler**, **Cloudflare One**, **Prisma SASE**, **Netskope One**, **Cato**, and **Cisco Secure Access** are **SASE/SSE platforms**—they converge networking and security with global private backbones . **Forcepoint ONE** is explicitly **SSE only**—security without SD-WAN . **Tailscale** and **OpenZiti** are **zero-trust overlays**—they provide identity-based connectivity but do not include SWG, CASB, or DLP . These solve different problems and are often combined.
- **Cloudflare One's free tier is genuinely free for 50 users**: **$0 forever** with access controls, threat protection, RBI, and PII-excluded logging . **Advanced DLP profiles, custom datasets, OCR, and DLP logs require Contract plans** .
- **Prisma SASE implementation complexity is a recurring criticism**: Gartner Peer Insights reviewers cite **"high pricing"** and **"roll-out can be complex"** alongside praise for unified security and networking . Budget for implementation effort beyond license cost.
- **Cato's modular adoption is a positioning claim, not a technical guarantee**: Each module (AI Security, SD-WAN, SSE, UZTNA) stands on its own, and adding modules compounds value through a converged foundation—but "zero integration effort" is not guaranteed . **Named a Leader in the 2025 Gartner Magic Quadrant for SASE Platforms** .
- **Netskope One is data-centric SSE**: DLP/CASB are the "center of gravity"—choose Netskope if the board's #1 concern is data (who touched it, what left, where it sits) . **Pricing benchmark ~$12–$18/user/month**, scaling with DLP/CASB scope and NewEdge egress .
- **Zscaler's sovereignty story is architectural, not contractual**: **Isolated control, data, and logging planes** ensure sensitive data never leaves its jurisdiction; **in-region SSL inspection** decrypts and inspects locally so files never leave the jurisdiction . **Zscaler owns and operates its own cloud**—unlike providers reliant on third-party infrastructure .
- **Tailscale's Forrester TEI numbers are vendor-commissioned**: **213% ROI, $1.2M infrastructure savings, <6 months payback, 70% lower breach exposure** are from a 2026 Forrester Consulting study commissioned by Tailscale . Treat as vendor-published evidence, not independent validation.
- **Versa's "sovereign SASE" means you operate the infrastructure**: Deployed on the **customer's own infrastructure** with consumption-based pricing—small right-to-use fee per gateway, then pay-per-service per tenant . "Sovereign" is a deployment model, not a managed service.

---

**Made for security architects, network engineers, and platform teams evaluating Zero Trust Security Exchange and SASE infrastructure.**  
Let's make Zero Trust choices more open, architecture-aware, and honestly scoped.
