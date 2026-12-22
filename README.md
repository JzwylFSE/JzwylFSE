<div align="center">
  <a href="https://jahswillcloud.vercel.app">
    <img src="./assets/banner.png" alt="Jah'swill Simeon — Cloud & DevOps Engineer" width="100%" />
  </a>

  <p>
    <em>Designing fail-closed Microsoft Azure networks, hardened multi-tier Docker stacks, and automated CI/CD rollback pipelines.</em>
  </p>

  <p>
    <a href="https://jahswillcloud.vercel.app"><strong>Portfolio</strong></a> &nbsp;•&nbsp;
    <a href="https://jahswillcloud.vercel.app/resume"><strong>Resume</strong></a> &nbsp;•&nbsp;
    <a href="https://www.linkedin.com/in/jahswill-simeon/"><strong>LinkedIn</strong></a> &nbsp;•&nbsp;
    <a href="https://x.com/jahswill_dev"><strong>X</strong></a> &nbsp;•&nbsp;
    <a href="mailto:jahswillsimeon@gmail.com"><strong>Email</strong></a>
  </p>
</div>

---

```yaml
apiVersion: portfolio/v1
kind: CloudDevOpsEngineer
metadata:
  name: jahswill-simeon
  handle: JzwylFSE
  location: Port Harcourt, Nigeria (UTC+1)
spec:
  focus:
    - Microsoft Azure Networking (VNets, CIDR Sizing, NSG Matrices)
    - Container Hardening & Multi-Tier Docker Compose Isolation
    - GitHub Actions CI/CD, Immutable Versioning & Fast Rollbacks
    - Linux Administration, UFW Firewalls & Bash/Azure CLI Automation
  principles:
    - design-first & fail-closed networking
    - zero :latest tags — immutable artifacts only
    - automate provisioning, verification & recovery
  portfolio: https://jahswillcloud.vercel.app
```

---

## Featured Systems

| System | Architecture | Verified Outcomes | Links |
| :--- | :--- | :--- | :--- |
| **FormFlow 3-Tier CI/CD** | Dual-network Docker Compose (`nginx:alpine` → non-root `node:22-alpine` → internal-only `postgres:15-alpine`) + GitHub Actions SSH pipeline | **19s** `workflow_dispatch` rollback · Zero `:latest` (`v1.0.<RUN>-<SHA>`) · Port 80-only ingress · **36h+** DB uptime | [Repo](https://github.com/WeAreCloudEngineers/formflow-3tier-cicd) · [Case](https://jahswillcloud.vercel.app/projects/formflow-3tier-cicd) |
| **RouteWell Azure VNet** | 3-tier Azure VNet (`10.10.0.0/16`) carved into `/27` Web, `/26` App (2× growth), and `/28` DB subnets via Bash + Azure CLI + `cloud-init` | **11-rule** fail-closed NSG matrix overriding `AllowVNetInBound` · Zero public App/DB IPs · Automated `verify.sh` checks | [Repo](https://github.com/WeAreCloudEngineers/routewell-azure-network-infrastructure) · [Case](https://jahswillcloud.vercel.app/projects/routewell-azure-network-infrastructure) |
| **Jah'swill Cloud** | Architecture-first Cloud/DevOps portfolio built with Next.js 16, TypeScript, and Tailwind v4 | Tier control matrices · Fault-injection postmortems · Inline PDF resume viewer · Keyboard navigation | [Repo](https://github.com/JzwylFSE/jahswillcloud) · [Live](https://jahswillcloud.vercel.app) |

---

## Core Toolkit

| Layer | Technologies |
| :--- | :--- |
| **Cloud & Networking** | `Microsoft Azure` · `VNets & Subnets` · `CIDR Planning` · `NSG Matrices` · `Azure CLI` · `Microsoft Entra ID (IAM/RBAC)` |
| **Containers & Web Infra** | `Docker` · `Docker Compose` · `NGINX` · `Alpine Linux` · `Container Healthchecks` · `Persistent Volumes` |
| **CI/CD, Linux & Automation** | `GitHub Actions` · `Linux Admin` · `UFW Firewalls` · `Bash / Shell` · `Cloud-Init` · `Git & PR Workflows` |
| **Application & Data** | `PostgreSQL` · `Python` · `Django` · `Node.js & Express` · `TypeScript` · `Next.js` |

---

## How I Engineer Infrastructure

- **Fail-Closed Networking:** Override default intra-VNet allow rules with explicit tier-to-tier NSG matrices, restrict public exposure to minimal ingress ports, and keep application/database tiers private-only.
- **Immutable Releases & Fast Recovery:** Tag every container build with run/commit immutability (`v1.0.<RUN>-<SHA>`), gate deploys on live `/api/health` + `/api/version` probes, and test one-click rollbacks under fault injection.
- **Scripted Lifecycle & Verification:** Replace manual portal clicks with repeatable Bash/Azure CLI provisioning (`deploy.sh`), automated connectivity verification (`verify.sh`), and guarded teardown scripts (`teardown.sh`).

---

<div align="center">

Open to **Cloud**, **DevOps**, and **Platform Engineering** roles — reach out via [LinkedIn](https://www.linkedin.com/in/jahswill-simeon/) or [jahswillsimeon@gmail.com](mailto:jahswillsimeon@gmail.com).

</div>
