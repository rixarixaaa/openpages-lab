# 🔬 RESEARCH.md — deepening the lab

Status of the research that backs this lab.

- ✅ **Grounded in IBM docs** (baked into Module 02):
  - **Custom ML Model button** — permissions, admin nav path, the 6 setup steps, side-panel results, field apply. ([Custom ML Models doc](https://www.ibm.com/docs/en/openpages/9.2.0?topic=integrations-custom-machine-learning-models))
  - **Extensions** — OpenAPI spec (JSON/YAML/YML, ≥1 server, first-GET default params for testing), auth methods (Basic / Bearer / API key / OAuth 2.0 restricted to IBM IAM + MCSP), SaaS allowlist, BYOM link. ([Extensions doc](https://www.ibm.com/docs/en/openpages/9.1.x?topic=guide-extensions))

- ⏳ **Open research prompts** — good exercises to run (and to keep the lab current as releases ship):

### Prompt A — OpenScale GenAI quality metrics (deepens Module 04)
> List the current watsonx.governance / Watson OpenScale **Generative AI quality** evaluation metrics (faithfulness, answer relevance, answer correctness, RAG metrics, ROUGE/BLEU, HAP/PII, etc.), what each means, and which deployment types (IBM Cloud vs AWS vs Software Hub) support runtime monitoring of them. Cite doc URLs.

### Prompt B — TechZone environment (deepens Module 05 + References)
> What IBM TechZone environment(s) let an IBMer practice OpenPages 9.2.x and watsonx.governance (incl. AI insights / Custom ML Models / AI Asset Discovery)? Give the collection name(s), how to reserve, typical reservation length, and any prerequisites. Cite TechZone/IBM sources.

### Prompt C — Shadow AI / AI Asset Discovery (enriches Module 03)
> Summarize IBM watsonx.governance **AI Asset Discovery** (Shadow AI): supported agent platforms + GA status, the 4-step setup (agent configuration with foundation + embeddings models, platform connections, user roles, dashboard), how governed-vs-shadow is decided (semantic similarity), and the explicit limits (what it canNOT auto-discover). Cite doc URLs.

---

> Tip: run these through your AI tool of choice, then **verify every claim against the cited IBM doc** before you trust it. That verify step is the whole skill.
