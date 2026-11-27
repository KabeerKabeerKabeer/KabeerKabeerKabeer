<h1 align="center">Hi, I'm Kabeer Ali 👋</h1>
<p align="center">
  <strong>Applied AI Engineer &amp; Data Scientist · LLMs, Recommender Systems, Causal Analytics &amp; Computer Vision</strong><br/>
  BS Data Science @ FAST-NUCES (Islamabad) · Ex-AI Intern @ NETSOL Technologies &amp; atomcamp Arabia
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kabeeralishah"><img src="https://img.shields.io/badge/LinkedIn-kabeeralishah-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn"/></a>
  <a href="mailto:kabeerali04@outlook.com"><img src="https://img.shields.io/badge/Email-kabeerali04%40outlook.com-1F3864?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### What I Build
- **Production LLM & Agentic Systems:** Multi-node **LangGraph** copilots, hybrid **RAG + Text-to-SQL** routing, AST-level SQL guardrails (`SQLGlot`), and pre-registered LLM confidence calibration under quantization (**Parallax FYP**).
- **Recommender Systems & Causal Analytics:** Two-stage retrieval + **LightGBM LambdaRank** recommenders (`0.23 ms` p95 latency), **Causal Uplift** budget optimization (`X-Learner`, bootstrap CIs, RTB FastAPI), and executive CTR-vs-margin tradeoff audits tracked in **MLflow**.
- **Reproducible ML Research & Auditing:** 2,990-fit counterfactual NIDS overlap & conformal calibration audit across 2.96M flows (4 domains), label-noise-robust deep learning, and quantized transformer inference.
- **Industrial Computer Vision & Data Engineering:** Multi-camera **YOLOv11** billet OCR tracking (`ByteTrack` + K-Means), 100–150m PPE detection toward **NVIDIA Jetson**, and high-throughput **DuckDB / PostgreSQL / MySQL** pipelines.

---

### Featured Repositories
| Project | Highlights | Core Stack |
| :--- | :--- | :--- |
| **[ecommerce-recommender-audit](https://github.com/KabeerKabeerKabeer/ecommerce-recommender-audit)** | Two-stage recommender (sparse co-visitation + BM25 SVD → `LGBMRanker`, `0.23 ms` p95) on **2.76M RetailRocket events / 466K SKUs** (`+132%` NDCG@10, `128×` coverage) + margin-aware Pareto audit (`+7.96%` margin for `-0.61%` CTR). | `Python`, `LightGBM`, `DuckDB`, `MLflow`, `Matplotlib` |
| **[adtech-causal-uplift-optimizer](https://github.com/KabeerKabeerKabeer/adtech-causal-uplift-optimizer)** | Causal uplift modeling (`X-Learner`, `T-Learner`, `LightGBM Uplift`, 8 MLflow runs) on **1M Criteo RCT rows** with zero-leakage Val→Test budget optimization (`-82%` spend, ROI `-27.8%` → `+203.3%`) & FastAPI RTB scoring. | `Python`, `LightGBM`, `MLflow`, `FastAPI`, `Seaborn` |
| **[nids-overlap-calibration-audit](https://github.com/KabeerKabeerKabeer/nids-overlap-calibration-audit)** | 10-salt counterfactual NIDS overlap & conformal calibration audit (**2,990 fits, 2.96M flows**, 4 domains); Upper-Envelope Mondrian triage cuts holdout FPR `<1%` (`0.92 ms/1K` flows) and lifts rare-attack recall up to `+26.3 pp`. | `Python`, `Scikit-Learn`, `LightGBM`, `SciPy`, `LaTeX` |
| **[NetAssist](https://github.com/KabeerKabeerKabeer/NetAssist)** | Enterprise hybrid **LangGraph** AI copilot (built @ NETSOL) routing across **ChromaDB** vector search & self-correcting **Text-to-SQL** (514 employee profiles, `SQLGlot` AST guardrails, Playwright SHA-256 delta-sync). | `LangGraph`, `FastAPI`, `ChromaDB`, `SQLite`, `Playwright`, `SQLGlot` |
| **[Lexgaurd-RAG](https://github.com/KabeerKabeerKabeer/Lexgaurd-RAG)** | Agentic RAG legal contract compliance auditor benchmarked across 30 scenarios (**80% pass rate**, **87.5% hallucination resistance**, **7.4s** latency). | `LangGraph`, `LangChain`, `Llama-3.3-70B`, `ChromaDB`, `Streamlit` |
| **[Regulatory-Agent-Pipeline](https://github.com/KabeerKabeerKabeer/Regulatory-Agent-Pipeline)** | Multi-provider regulatory data ingestion, strict cross-source consensus engine, and PostgreSQL JSONB servicing API for autonomous LLM agents (**5.4 ms p95** vs. 200 ms SLA, Docker Compose, 14 tests). | `FastAPI`, `PostgreSQL`, `Docker`, `Pydantic`, `Pytest` |
| **[RealTimeETL](https://github.com/KabeerKabeerKabeer/RealTimeETL)** | Multi-threaded **HYBRIDJOIN** streaming ETL into a MySQL Star Schema with MD5 partitioning, reconciling **550K rows** and eliminating a **152-hour** bottleneck. | `Python`, `MySQL`, `SQL`, `Multi-threading` |

---

### Core Stack
- **Languages & Querying:** `Python` · `SQL` · `R` · `C++`
- **Analytics & Visualisation:** `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Plotly` · `DuckDB` · `Causal Uplift`
- **AI / ML & Search:** `PyTorch` · `LightGBM` · `Scikit-Learn` · `Ultralytics (YOLOv11)` · `LangGraph` · `LangChain` · `ChromaDB` · `OpenCV`
- **MLOps & Infra:** `MLflow` · `FastAPI` · `PostgreSQL` · `SQLite` · `MySQL` · `Playwright` · `Docker` · `Git` · `CI/CD`

---

📫 **Open to Remote Junior Data Scientist & Applied AI / ML Engineer roles (full European timezone overlap).** Reach out at `kabeerali04@outlook.com`.
