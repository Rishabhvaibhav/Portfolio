<div align="center">

# Rishabh Vaibhav — Portfolio & Engineering Knowledge Base

**Gen AI Data Engineer** · Production ETL Pipelines · Large-Scale Web Scraping · Agentic AI Systems

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-5ea8a7?style=for-the-badge&logo=githubpages&logoColor=0c0d10)](https://rishabhvaibhav.github.io/Portfolio/)
[![All-in-One Guide](https://img.shields.io/badge/All--in--One_Guide-161922?style=for-the-badge&logo=readthedocs&logoColor=5ea8a7)](https://rishabhvaibhav.github.io/Portfolio/notes/all-in-one-concept.html)
[![Download Resume](https://img.shields.io/badge/Download_Resume-12141a?style=for-the-badge&logo=adobeacrobatreader&logoColor=5ea8a7)](https://rishabhvaibhav.github.io/Portfolio/assets/resume/resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rishabh-vaibhav)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rishabhvaibhav)

</div>

---

## Live Links & Quick Access

| Resource | Description | Live URL |
| :--- | :--- | :--- |
| **Main Portfolio** | Interactive system architectures, experience, metrics & contact | [rishabhvaibhav.github.io/Portfolio](https://rishabhvaibhav.github.io/Portfolio/) |
| **Resume (PDF)** | Direct downloadable resume | [assets/resume/resume.pdf](https://rishabhvaibhav.github.io/Portfolio/assets/resume/resume.pdf) |
| **All-in-One Master Guide** | Unified Data Eng, GenAI, Scraping, AI, SWE & Backend guide + SVG graphs | [notes/all-in-one-concept.html](https://rishabhvaibhav.github.io/Portfolio/notes/all-in-one-concept.html) |

---

## Engineering Notes & Interview Prep

All study guides share the portfolio's unified dark-mode design system (`#0c0d10` canvas, `#12141a` surface, `#5ea8a7` accent) with sticky cross-navigation.

| Track | Core Topics Covered | Live URL |
| :--- | :--- | :--- |
| **Data Engineering** | ETL/ELT, Medallion Architecture, Spark Catalyst & Shuffle, Airflow, Kafka, CDC, Lakehouse | [Open Notes →](https://rishabhvaibhav.github.io/Portfolio/notes/data-engineering.html) |
| **GenAI & Agentic Systems** | Hybrid RAG, LangGraph State Machines, Reranking, RAGAS Evals, LoRA/QLoRA, Guardrails | [Open Notes →](https://rishabhvaibhav.github.io/Portfolio/notes/genai-notes.html) |
| **Web Scraping & Anti-Bot** | Playwright Stealth, TLS/JA3 Fingerprinting, `curl_cffi`, Proxy Rotation, Distributed Crawlers | [Open Notes →](https://rishabhvaibhav.github.io/Portfolio/notes/web-scraping.html) |
| **Databases & Cloud** | PostgreSQL MVCC & Indexing, Redis, Snowflake, BigQuery, AWS EKS / S3 / IAM | [Open Notes →](https://rishabhvaibhav.github.io/Portfolio/notes/database-cloud.html) |
| **DevOps & Tools** | Docker, Kubernetes, Helm, GitHub Actions, GitLab CI, SonarQube, Prometheus & Sentry | [Open Notes →](https://rishabhvaibhav.github.io/Portfolio/notes/devops-tools.html) |
| **Languages, Backend & UI** | Python Internals, Asyncio, FastAPI, REST/gRPC, Caching, Rate Limiting & System Design | [Open Notes →](https://rishabhvaibhav.github.io/Portfolio/notes/languages-backend-ui.html) |

---

## Repository Structure

```text
.
├── index.html                        # Main portfolio & system architecture showcase
├── README.md                         # Project documentation & live links
├── assets/
│   └── resume/
│       └── resume.pdf                # Downloadable resume
└── notes/
    ├── all-in-one-concept.html       # Unified master guide with interactive SVG graphs
    ├── data-engineering.html         # Data Engineering deep dive
    ├── genai-notes.html              # GenAI & Agentic AI deep dive
    ├── web-scraping.html             # Web Scraping & Anti-Bot deep dive
    ├── database-cloud.html           # Databases & Cloud deep dive
    ├── devops-tools.html             # DevOps & CI/CD deep dive
    └── languages-backend-ui.html     # Languages, Backend & UI deep dive
```

---

## Local Development

Clone the repository and serve it locally with Python:

```bash
git clone https://github.com/Rishabhvaibhav/Portfolio.git
cd Portfolio
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
