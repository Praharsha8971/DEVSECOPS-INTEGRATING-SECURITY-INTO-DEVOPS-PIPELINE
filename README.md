# 🔐 DevSecOps: Integrating Security into the DevOps Pipeline

> A final year B.E. project by students of the Department of Computer Science & Engineering, East Point College of Engineering and Technology, Bengaluru (VTU, 2025–26).

---

## 👥 Team

| Name | USN |
|------|-----|
| Praharsha S | 1EP22CS072 |
| Ranjith K | 1EP22CS080 |
| Sikendar Kumar L | 1EP22CS095 |
| Tarun S Bhagi | 1EP22CS110 |

**Guide:** Mrs. Revathi K, Asst. Professor, Dept. of CSE, EPCET

---

## 📌 Abstract

This project implements an end-to-end **DevSecOps pipeline** that integrates security at every stage of the software development lifecycle — from code commit to production deployment. The pipeline leverages **GitLab CI/CD** and **Docker** for automation and containerization, and incorporates security tools including **Trivy**, **Snyk**, and **OWASP ZAP**. The application is built with a **React.js** frontend and **Node.js** backend.

---

## 🚀 Pipeline Overview

```
Code Commit → Install → Test → Build Docker Images → SAST → Dependency Scan (Snyk)
→ Container Scan (Trivy) → DAST (OWASP ZAP) → Publish to DockerHub → Deploy (Docker Compose)
```

Each stage must pass before proceeding. Insecure builds are **blocked automatically**.

---

## 🛠️ Tech Stack

### Application
- **Frontend:** React.js + Vite
- **Backend:** Node.js (Express)
- **Containerization:** Docker & Docker Compose

### CI/CD & Security Tools
| Tool | Purpose |
|------|---------|
| GitLab CI/CD | Pipeline automation |
| DeepSource / SAST | Static code analysis |
| Snyk | Dependency vulnerability scanning |
| Trivy | Container image scanning |
| OWASP ZAP | Dynamic Application Security Testing (DAST) |
| DockerHub | Container registry |

---

## 🏗️ System Architecture

```
Code Development
       │
       ▼
GitHub Actions / GitLab CI/CD Pipeline
       │
  ┌────┴────────────────┐
  │                     │                      │
Static Code         Dependency &          Dynamic Testing
Analysis (SAST)     Container Scan           (OWASP ZAP)
                    (Snyk + Trivy)
  └────┬────────────────┘
       │
       ▼
Docker Build → Container Image Creation
       │
       ▼
Docker Compose Multi-Container Deployment
       │
       ▼
   Secure Release
```

---

## ⚙️ Pipeline Stages (`.gitlab-ci.yml`)

```yaml
stages:
  - install
  - test
  - build
  - security       # SAST + Snyk + Trivy
  - dast           # OWASP ZAP
  - publish        # DockerHub push
  - deploy         # Docker Compose
```

---

## 🔒 Security Scans & Results

### ✅ SAST (DeepSource)
- No critical issues found in static code analysis.

### ✅ Snyk Dependency Scan
- **0 known vulnerabilities** detected across frontend and backend dependencies.

### ✅ Trivy Container Scan
- Frontend image: Critical/High CVEs identified with **fixed versions** listed.
- Backend image: One high-severity finding (`cross-spawn`) with patched version available.

### ✅ OWASP ZAP DAST Scan
- **0 High** severity alerts
- Medium: Cross-Domain Misconfiguration (CORS)
- Low: Permissions Policy header not set, Server leaks version info
- Informational: Storable and cacheable content

---

## 🧪 Test Results Summary

| Test | ID | Result |
|------|----|--------|
| API Health Check | UTC-1 | ✅ Pass |
| Docker Image Build | UTC-2 | ✅ Pass |
| GitLab CI Trigger | UTC-3 | ✅ Pass |
| GitLab CI + Trivy Integration | ITC-1 | ✅ Pass |
| GitLab CI + Snyk Integration | ITC-2 | ✅ Pass |
| Full Pipeline Execution | STC-1 | ✅ Pass |
| OWASP ZAP DAST Scan | STC-2 | ✅ Pass |

---

## 📋 Requirements

### Hardware (Minimum)
- Processor: Intel i5 / AMD Ryzen 5 or higher
- RAM: 8 GB (16 GB recommended)
- Storage: 20 GB free space
- OS: Windows 10, Ubuntu, or macOS

### Software
- Node.js, React/Vite
- Docker & Docker Compose
- GitLab account (with CI/CD runners)
- Snyk CLI
- Trivy
- OWASP ZAP

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://gitlab.com/<your-group>/BANKING-devsecops_major.git
cd BANKING-devsecops_major

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Run with Docker Compose
cd ..
docker-compose up --build
```

The frontend will be available at `http://localhost:80` and the backend API at `http://localhost:3000`.

### API Endpoints
| Endpoint | Description |
|----------|-------------|
| `GET /api/health` | Health check — returns `{ ok: true, ts: <timestamp> }` |
| `GET /api/balance` | Balance check — returns `{ account, balance }` |

---

## 📁 Repository Structure

```
BANKING-devsecops_major/
├── .github/workflows/      # GitHub Actions (mirroring)
├── backend/                # Node.js API
├── docs/                   # Project documentation
├── frontend/               # React + Vite app
├── reports/                # Security scan reports
├── scripts/                # Helper scripts
├── .gitlab-ci.yml          # GitLab CI/CD pipeline definition
├── deepsouce.toml          # SAST configuration
├── docker-compose.yml      # Multi-container deployment
└── README.md
```

---

## 🔮 Future Enhancements

1. **Full DAST integration** — automated runtime scanning on every deploy
2. **IaC Security Scanning** — Checkov / Terrascan for Terraform & Kubernetes templates
3. **Kubernetes deployment** — auto-scaling, rolling updates, high availability
4. **Monitoring stack** — Prometheus + Grafana + ELK for real-time observability
5. **Multi-cloud support** — AWS, Azure, GCP via GitLab Runner

---

## 📄 Publication

This project was published in the **International Journal of Innovative Research in Computer and Communication Engineering (IJIRCCE)**, Volume 13, Issue 12, January 2026.

---

## 📚 References

- Forsgren, Humble & Kim — *Accelerate: The Science of Lean Software and DevOps*, IT Revolution Press, 2018
- OWASP Foundation — *OWASP Top 10*, 2021
- Red Hat — *DevSecOps: Integrating Security into CI/CD Pipelines*, 2021
- Snyk Ltd. — *State of Open Source Security*, 2022
- Aqua Security — *Container Security Best Practices for DevOps and DevSecOps*, 2020

---

## 📜 License

This project is submitted in partial fulfillment of the B.E. degree in Computer Science & Engineering, Visvesvaraya Technological University, Belagavi.
