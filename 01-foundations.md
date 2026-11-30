# 00 · Foundations

> **Goal:** be able to explain, in plain English, what GRC is, why OpenPages exists, and how the whole ecosystem fits together.

---

## 1. What is GRC?

**GRC = Governance, Risk, Compliance.**

Analogy: a big bank is like a giant city. It has:
- thousands of **rules** it must follow (regulations),
- tons of things that could **go wrong** (risks),
- **safety measures** to prevent them (controls),
- and regulators who show up and say *"prove you're handling all this."*

You can't run that on spreadsheets. **GRC software is the system that tracks all of it** — every risk, every control, who owns it, and the evidence you're managing it.

## 2. Why OpenPages?

**OpenPages is IBM's GRC platform** — the "risk & compliance headquarters" for an enterprise. It's the **system of record**: a huge, organized database + workflows for risks, controls, policies, regulations, issues, and audits.

**Why it exists / the value:**
1. **One source of truth** — no more scattered spreadsheets.
2. **Audit-ready** — auto-collects the evidence regulators demand.
3. **Connects AI governance to the rest of the bank's risk** — so AI risk isn't a silo (this is the watsonx.governance play).

**Where it's heading:** 9.2 brought AI *into the execution layer* of GRC; 9.2.1 = "AI at scale"; 9.2.2 = "operationalizing AI-powered GRC." (See [References](07-references.md).) The whole product direction is **AI embedded into GRC work.** That's why your AI-button/Extensions work matters.

## 3. The ecosystem (draw this in your head)

```
            OpenPages  ← the GRC engine (risks, controls, compliance)
                │
      watsonx.governance  ← OpenPages + AI-governance features
          ├── AI Factsheets    (the model's "nutrition label")
          ├── Model Inventory   (list of all your AI)
          └── OpenScale         (the model's "health monitor")
```

**The key insight most people miss:** watsonx.governance's **"Governance Console" IS OpenPages under the hood** (the Model Risk Governance / MRG solution). Same engine. So if you know OpenPages, you basically know watsonx.governance. (More in [Module 03](04-watsonx-governance.md).)

## 4. Glossary (first-pass — you'll deepen these)

| Term | Plain meaning |
|---|---|
| **GRC** | Governance, Risk, Compliance |
| **Object** | A record type in OpenPages (Risk, Control, Policy, Issue…) |
| **Field** | A piece of data on an object (Description, Category…) |
| **View** | The screen/form a user sees for an object |
| **Workflow** | The review/approval stages a record moves through |
| **MRG** | Model Risk Governance — the OpenPages solution watsonx.gov is built on |
| **AI Factsheet** | Auto-collected record of everything about an AI model |
| **OpenScale** | Monitors deployed models (accuracy, drift, bias, quality) |
| **BYOM** | Bring Your Own Model — plug an external model into OpenPages |

---

## ✅ Teach it back (don't skip)
Say these out loud, no notes:
1. What is OpenPages and why does it exist? *(hint: "the risk & compliance HQ…")*
2. How does watsonx.governance relate to OpenPages?
3. Name the 3 value props of OpenPages.

If you fumble any, re-read that part and try again. **That's the actual learning.**

## 📝 Your turn
Create a `NOTES.md` here and write — in **your own words** — the OpenPages ecosystem. If you can draw the diagram from memory, you own this module.

## 🔗 References
- [IBM OpenPages product page](https://www.ibm.com/products/openpages)
- [9.2 — AI into the execution layer of GRC](https://www.ibm.com/new/announcements/ibm-openpages-9-2-brings-ai-into-the-execution-layer-of-grc)
- [9.2.1 — From AI foundation to AI at scale](https://www.ibm.com/new/announcements/ibm-openpages-9-2-1-from-ai-foundation-to-ai-at-scale)
- [9.2.2 — Operationalizing AI-Powered GRC](https://www.ibm.com/new/announcements/ibm-openpages-9-2-2-operationalizing-ai-powered-grc)
