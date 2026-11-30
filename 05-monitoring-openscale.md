# 04 · Monitoring with OpenScale

> **Goal:** understand what gets monitored, where — and the subtle trap that the word "accuracy" means two different things.

---

## 1. OpenScale = the model health monitor

**Watson OpenScale** (inside watsonx.governance) watches **deployed models**:
- **Accuracy / quality** — are predictions correct vs. labeled feedback?
- **Drift** — is the model getting worse over time as the world changes?
- **Bias / fairness** — is it treating groups unfairly?
- **GenAI quality** — for LLMs: faithfulness, answer relevance, answer correctness, RAG metrics (context relevance), ROUGE/BLEU, HAP/PII detection.

Think **Fitbit for your AI** — continuous vital signs.

## 2. Model monitoring vs. agent monitoring (don't confuse these)

Two different planes:

| | Watches | Metrics |
|---|---|---|
| **watsonx.governance / OpenScale** | **Models** | accuracy, drift, bias, quality, GenAI quality |
| **watsonx Orchestrate control plane / AgentOps** | **Agents** | success rate, latency, tokens, cost, tool-call accuracy, journey completion |

**The "accuracy" trap:** both show a metric called *accuracy* but they mean different things:
- OpenScale accuracy = *did the model predict correctly* (vs. labeled feedback).
- wxO accuracy = *did the agent do the right thing* (right tool, right answer).
Same word, different definition. Don't treat them as interchangeable.

## 3. How they connect

Turn on agent monitoring in Orchestrate → agent eval metrics **flow into watsonx.governance as governance evidence.** BUT wx.gov doesn't *run* OpenScale drift/bias on the agent traces — the day-to-day ops dashboards (latency, cost) stay in the wxO control plane. So: *"agent evidence lands in wx.gov,"* NOT *"one dashboard aggregates everything."*

## 4. For LLMs specifically (what you'll get asked)

To track a **model/prompt's** quality — faithfulness, answer correctness, RAG metrics — as a governance monitor → that's **OpenScale's "Generative AI quality"** evaluation. (Those same metric *names* also appear in wxO agent evals, but scoped to the agent's answers, not the raw model.)

---

## ✅ Teach it back
1. What does OpenScale monitor, in 4 words? *(accuracy, drift, bias, quality)*
2. Explain the "accuracy means two things" trap.
3. If a client asks "do I need OpenScale to track LLM faithfulness?" — what's the honest answer?

## 📝 Your turn
In `NOTES.md`: draw the two-plane picture (model monitoring vs. agent monitoring) and write one sentence on how they connect.

## 🔗 References
- [watsonx.governance — Model Governance](https://www.ibm.com/products/watsonx-governance/model-governance)
- [Setting up model governance with IBM OpenPages](https://dataplatform.cloud.ibm.com/docs/content/wsj/model/wos-risk-openpages-mrg.html)
- *(Grok-fill: current OpenScale GenAI-quality metric list + which deployments support runtime monitoring — see RESEARCH.md, prompt 3)*
