# 03 · watsonx.governance

> **Goal:** understand that watsonx.governance *is* OpenPages with AI-governance on top — and what Factsheets, model inventory, and Shadow AI discovery do.

---

## 1. The Governance Console = OpenPages (MRG)

The **"Governance Console"** in watsonx.governance is **OpenPages under the hood** — specifically the **Model Risk Governance (MRG)** solution. Same object model (you'll see `AGENT_`, `MOD_`, `MET_` record IDs, Library > MRG, Task/Activity/Admin tabs, workflow stages).

**So:** a shop can get all this governance **without standing up OpenPages separately** — watsonx.governance SaaS *bundles* the console. Governance-as-a-service.

## 2. AI Factsheets — the model's "nutrition label"

A **Factsheet** is an auto-collected record of **everything about an AI model** across its lifecycle: who built it, what data, performance, version, approvals, deployment. Think **nutrition label + birth certificate**.

- Factsheets **automatically log and monitor model facts** — so you're not manually chasing them.
- They tie to a **model inventory** (the master list of your models).
- **OpenPages integration:** Factsheets integrate with OpenPages so model facts flow into the GRC system of record → end-to-end model governance.

## 3. Model Inventory

The **master list** of every AI model/agent the org governs, organized into **use cases** that track each model's lifecycle (dev → validation → production). If it's not in the inventory, governance doesn't know it exists — which leads to…

## 4. Shadow AI / AI Asset Discovery

**Shadow AI** = AI agents running with zero governance — nobody registered them, no owner, no risk review (like shadow IT).

**AI Asset Discovery** auto-scans your **agent platforms** (watsonx Orchestrate, Amazon Bedrock AgentCore, Microsoft Foundry; Google Vertex coming) and:
1. Calls each platform's management API to **list every agent** registered there.
2. Pulls each agent's **metadata** (model, tools, MCP servers, collaborators).
3. Uses an **embeddings model** to check: is there already a matching record in our governed inventory? The **match % = semantic similarity** to the closest governed record. No match → **Shadow**.
4. **Govern** a shadow agent → auto-creates a full Agent record + Use Case + workflow, and (if wired) syncs **live production metrics** from the runtime.

**Honest limit (say it):** it only sees platforms you **connect + it supports**. A rogue agent on an unconnected platform is invisible. It replaces *"please self-report your AI"* with *"governance plugs into the platforms and pulls everything"* — better, not psychic. **And it's agents only** — NOT traditional ML models or GenAI prompts (those are governed by register + monitor, not auto-discovered).

---

## ✅ Teach it back
1. What *is* the Governance Console, really?
2. What's an AI Factsheet and why does it matter?
3. How does Shadow AI discovery decide an agent is "ungoverned"? *(hint: semantic match %, not a rules engine)*
4. What's the honest limit of Shadow AI discovery?

## 📝 Your turn
In `NOTES.md`: explain to a pretend client why a bank that already has models "under people's desks" should care about model inventory + Factsheets + discovery. Make it a *value* story, not a feature list.

## 🔗 References
- [watsonx.governance — Model Governance](https://www.ibm.com/products/watsonx-governance/model-governance)
- [Tracking models with AI Factsheets](https://dataplatform.cloud.ibm.com/docs/content/wsj/analyze-data/factsheets-using-inventory.html)
- [AI Factsheets — IBM Docs](https://www.ibm.com/docs/en/software-hub/5.2.x?topic=services-ai-factsheets)
- [Setting up model governance with IBM OpenPages (MRG)](https://dataplatform.cloud.ibm.com/docs/content/wsj/model/wos-risk-openpages-mrg.html)
- [watsonx.governance use case — IBM Docs](https://www.ibm.com/docs/en/watsonx/w-and-w/2.3.x?topic=cases-watsonxgovernance-use-case)
