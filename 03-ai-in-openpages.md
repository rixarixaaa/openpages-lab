# 02 · AI in OpenPages ⭐ (your lane)

> **Goal:** master the patterns for putting AI *inside* OpenPages — the buttons, the models behind them, Extensions to agents, and the embedded chat. This is the module to know cold.

---

## The big picture: 4 ways AI shows up in OpenPages

| Pattern | What it is | Analogy |
|---|---|---|
| **1. AI Insight button (Custom ML Model)** | A button on a record that calls a model and fills a field/shows a suggestion | Vending machine — press, get one answer |
| **2. Prompt template / BYOM** | The actual model/prompt behind that button (watsonx.ai or your own) | The recipe the vending machine uses |
| **3. Extensions** | Lets a button/action call any REST API — e.g. a **wxO agent** — and map the answer back | A universal phone line to a whole team |
| **4. Embedded AI chat agent** | A chat window inside OpenPages (watsonx Assistant / Orchestrate) | A help-desk chat bubble |

**Know the difference between #3 and #4** — a chat *window* (#4) is NOT the same as a button calling an agent (#3). People mix these up constantly.

---

## 1. AI Insight buttons (Custom Machine Learning Models)

The **Custom ML Models** integration lets you deploy a model and use **input data from OpenPages fields** to generate **live insights/suggestions** in a view.

**Permissions (two of them):**
- To *see* insights, a user needs `All Permissions > SOX > User Interfaces > Show AI Insights`.
- To *configure* them, an admin needs the **Custom Machine Learning Models** application permission — otherwise the menu stays hidden.

**Where admins set it up:** `Open Administration menu > Integrations > Custom Machine Learning Models`.

**The setup, step by step (doc-accurate):**
1. **Model prep** — a data scientist trains/tests the model for accuracy.
2. **Connection** — connect OpenPages to the model: Watson Machine Learning (IBM Cloud), Cloud Pak for Data, NLU, or an **external service via an Extension** (that's the hook to #3).
3. **Inputs** — map OpenPages fields as model inputs; you must know the **fields, their data types, and the order**.
4. **Outputs** — use **JSONata** to extract the useful bits from the model's response.
5. **Guidance** — configure the help text OpenPages shows with results.
6. **View integration** — add the model to a **Task or Report view**; it either runs automatically or the user triggers it (the button).

**At runtime:** results appear in a **side panel** of the view. The model can **suggest field values** — fields get set **automatically** or the **user applies them manually** (e.g. "Map to Risk").

> **Example use cases you've seen:** UC2 = "Analyze Risk Statement Quality" (5-W quality check); UC3 = Basel risk classification (ranked Category/Sub-Category/Example + a relevance score, with "Map to Risk").

## 2. Where the prompt lives (BYOM) — the architecture question

The model behind the button can be:
- a **watsonx.ai prompt template** ("just a prompt call"), or
- a **custom/your-own model** (BYOM), or
- (modern) a **watsonx Orchestrate agent** reached via an Extension.

**The principle:** don't bury the prompt inside the OpenPages button config. The best home is **one central place** — ideally a **wxO agent** — so it's versioned, reusable, governable, *and* every call is observable in the control plane. (Recipe → cash register vs. a chef who logs every order.)

## 3. Extensions → calling a wxO agent (your next level)

An **Extension** connects OpenPages to **virtually any REST endpoint**, using an **OpenAPI/Swagger spec** — it's also the backbone of the **BYOM** framework (and advanced uses like FAIR / Monte Carlo simulations).

**Doc-accurate specifics:**
- The spec can be **JSON, YAML, or YML**, and needs **at least one server** defined.
- It must include **default values for all URL/path params in the first GET operation** — because OpenPages uses that **first GET to test connectivity + auth.** (No GET = you can't test it, but you can still enable it. For a custom-ML connection you test via the Custom ML config UI, where a GET isn't required.)
- **Auth methods supported:** Basic, **Bearer token**, **API key** (with customizable header + token prefixes), and **OAuth 2.0** — *currently restricted to IBM's IAM API keys + MCSP.*
- **SaaS allowlist:** server domains must be on the approved allowlist (e.g. Azure, AWS Lambda, Google Cloud, OpenAI, Llama endpoints).

**The 4 pieces to wire (for a wxO agent):**
1. **Endpoint** — the wxO agent's chat/completions URL (a server in the spec).
2. **OpenAPI spec** — describes the endpoint; give the first GET default params so it's testable.
3. **Auth** — OAuth 2.0 with an IBM IAM API key (token exchange) — *never hardcode secrets in the spec.*
4. **Response mapping (JSONata)** — pull the agent's answer out of the JSON into the target field.

**Why it's the upgrade:** same button, but the prompt now lives in a **wxO agent** → orchestration (multi-step, tools) **and** the control plane (traces, tokens, cost, governance).

## 4. Embedded AI chat agent

A chat window embedded in OpenPages. Config (`Integrations → AI chat agent`): choose **watsonx Assistant** or **watsonx Orchestrate**, paste `agentId` / `orchestrationID` / `hostURL` / loader `src` (+ an RS256 private key if the web chat is secured). Gives you a conversational assistant in the UI — **separate** from the button/Extension pattern.

---

## ✅ Teach it back
1. Walk through what happens, end-to-end, when a user clicks an AI button.
2. Where can the prompt live, and where *should* it live — and why?
3. What's the difference between an **Extension** and the **embedded chat agent**?
4. Name the 4 pieces you wire for an Extension to a wxO agent.
5. Why does "Map to Risk" only work if the suggestion matches a real picklist value?
6. Which auth methods do Extensions support — and what's the catch on OAuth 2.0?

## 📝 Your turn (ties to your assignment)
In `NOTES.md`, document the AI button **you already built**, end to end — where the prompt lives, how the button calls it, how the answer maps back (JSONata), what handles auth. Figure out each piece *without AI first*, then verify. **If you can write that runbook, you own this module.**

## 🔗 References
- [Custom Machine Learning Models — IBM Docs](https://www.ibm.com/docs/en/openpages/9.2.0?topic=integrations-custom-machine-learning-models)
- [Extensions — IBM Docs](https://www.ibm.com/docs/en/openpages/9.1.x?topic=guide-extensions)
- [Adding a model view — IBM Docs](https://www.ibm.com/docs/en/openpages/9.2.x?topic=models-adding-model-view)
- [OpenPages REST API V2 — IBM API Hub](https://developer.ibm.com/apis/catalog/openpages--ibm-openpages-with-watson-rest-api-v2/)
