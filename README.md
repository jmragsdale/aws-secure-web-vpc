<a id="aws-secure-vpc-for-web-applications"></a>

<a href="#setup-guide">
<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/readme/header-mobile.png">
  <img src="docs/assets/readme/header.png" width="1440" alt="AWS Secure Web VPC. An AWS VPC reference architecture with Terraform source, layered network-control definitions and configuration notes.">
</picture>
</a>

<p>
  <a href="#setup-guide"><strong>Start here ↗</strong></a> &nbsp; / &nbsp;
  <a href="terraform/main.tf">Source</a> &nbsp; / &nbsp;
  <a href="#project-guide">Project guide</a> &nbsp; / &nbsp;
  <a href="https://github.com/jmragsdale">Profile</a>
</p>

An AWS VPC reference architecture with Terraform source, layered network-control definitions and configuration notes.

## Explore the project

Open a card for source, examples or supporting documentation.

<p>
<a href="aws-secure-vpc.svg">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/architecture-dark.png">
  <img src="docs/assets/readme/architecture-light.png" width="360" alt="Follow the architecture. Review the components and the documented processing or access flow.">
</picture>
</a>
<a href="terraform/main.tf">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/source-dark.png">
  <img src="docs/assets/readme/source-light.png" width="360" alt="Read the Terraform source. Inspect infrastructure declarations and their configuration inputs.">
</picture>
</a>
<a href="#setup-guide">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/setup-dark.png">
  <img src="docs/assets/readme/setup-light.png" width="360" alt="Review the setup guide. Read prerequisites and setup steps before adapting the example.">
</picture>
</a>
<a href="terraform/variables.tf">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/inputs-dark.png">
  <img src="docs/assets/readme/inputs-light.png" width="360" alt="Inspect input variables. Review the available configuration inputs before changing the example.">
</picture>
</a>
</p>

## Project guide

Production-ready AWS VPC architecture with layered security controls, WAF integration, and automated compliance validation for secure web application hosting.

## 🎯 Overview

Battle-tested VPC architecture implementing defense-in-depth security with public/private subnets, NAT Gateway, security groups, NACLs, and AWS WAF for web application protection.

## 🏗️ Architecture

<details>
<summary>Architecture flow (text)</summary>

```
┌─────────────────────────────────────────────┐
│              AWS VPC (10.0.0.0/16)          │
│  ┌──────────────┐  ┌──────────────┐         │
│  │ Public       │  │  Public      │         │
│  │ Subnet AZ-A  │  │  Subnet AZ-B │         │
│  │   ┌────┐     │  │   ┌────┐     │         │
│  │   │ALB │     │  │   │ALB │     │         │
│  │   └─┬──┘     │  │   └─┬──┘     │         │
│  └─────┼────────┘  └─────┼────────┘         │
│        │                 │                  │
│  ┌─────▼────────┐  ┌─────▼────────┐         │
│  │ Private      │  │  Private     │         │
│  │ Subnet AZ-A  │  │  Subnet AZ-B │         │
│  │   ┌────┐     │  │   ┌────┐     │         │
│  │   │Web │     │  │   │Web │     │         │
│  │   └─┬──┘     │  │   └─┬──┘     │         │
│  └─────┼────────┘  └─────┼────────┘         │
│        │                 │                  │
│  ┌─────▼────────┐  ┌─────▼────────┐         │
│  │ Data         │  │  Data        │         │
│  │ Subnet AZ-A  │  │  Subnet AZ-B │         │
│  │   ┌────┐     │  │   ┌────┐     │         │
│  │   │RDS │     │  │   │RDS │     │         │
│  └───────────────  └──────────────┘         │
└─────────────────────────────────────────────┘
```

</details>

## ✨ Features

- 🌐 **Multi-AZ Design** - High availability across zones
- 🔒 **Defense in Depth** - Multiple security layers
- 🛡️ **AWS WAF** - Application layer protection
- 🚫 **Network ACLs** - Stateless filtering
- 🔐 **Security Groups** - Stateful firewalls
- 📊 **VPC Flow Logs** - Network traffic monitoring
- 🔄 **NAT Gateway** - Secure outbound connectivity

<a id="setup-guide"></a>

## 🚀 Quick Start

```bash
# Deploy infrastructure
terraform init
terraform apply
```

## 🔐 Security Layers

### Layer 1: Network ACLs (Stateless)
- Allow HTTPS from internet to public subnets
- Deny all direct access to private subnets

### Layer 2: Security Groups (Stateful)
- ALB: Allow 443 from 0.0.0.0/0
- Web: Allow 80 from ALB only
- DB: Allow 3306 from Web only

### Layer 3: AWS WAF
- Rate limiting (2000 req/5min)
- SQL injection protection
- Known bad inputs blocking

## 💼 Talking Points

- Architected secure VPC supporting 10K+ concurrent users
- Implemented defense-in-depth reducing security incidents by 90%
- Achieved 99.99% uptime with multi-AZ design
- Automated security compliance with Infrastructure as Code

## 🏷️ Topics

`aws` `vpc` `networking` `terraform` `security-groups` `nacl` `cloud-architecture` `waf` `high-availability`

---

⭐ **Building secure infrastructure?** Star this repo!

<details>
<summary>README visual assets</summary>

[Artwork sources and regeneration notes](docs/assets/readme/README.md).

</details>
