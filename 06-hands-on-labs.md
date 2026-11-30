# 05 · Hands-on Labs

> **Goal:** stop reading, start building. Four progressive labs. Each has a **definition of done** and a **teach-back**. Do them in order.
>
> **Rule for all labs:** figure it out *without AI first* — docs, poke the config, follow the data. Then use AI as a tutor to check yourself. Capture what you did in each lab's `lab-notes.md`.

---

## 🧪 Lab 1 — Explore a Risk (read-only, ~30 min)
**Goal:** get fluent in the object model on a real record.

Steps:
1. Open a Risk record. Identify: object type, 5 fields (+ their types), the view you're in, the workflow stage.
2. Find its relationships — what Controls/Issues is it linked to?
3. Switch views if you can (Grid vs Task) and notice what changes.

**Done when:** you can narrate a Risk record to someone — "this is a Risk, in X view, at Y stage, linked to these controls."
**Teach back:** what decides which view you saw?

---

## 🧪 Lab 2 — Document the AI button you built (~1–2 hrs) ⭐ your assignment
**Goal:** truly *own* the button-calls-a-template thing you already made.

Steps:
1. Trace every piece **without AI**:
   - Where does the prompt actually live?
   - How does the button call it? (which view, which fields are sent as input, in what order)
   - How does the answer get back into the field? (the **JSONata** output mapping)
   - What handles auth / the connection? (WML / Cloud Pak / external-via-Extension)
2. Write it up as a **1-page runbook** (`lab2-runbook.md`): "How the AI button works, end to end."
3. Then verify your understanding *with* AI — did you get anything wrong?

**Done when:** you can walk a teammate through it with **no notes**, and the runbook could let a new teammate rebuild it.
**Teach back:** the whole click → answer → field flow.

---

## 🧪 Lab 3 — Extension → wxO agent (the stretch, ~half day)
**Goal:** move the prompt out of the button and into a governed agent.

Steps:
1. Take the pattern from Lab 2. Instead of the button hitting a prompt template, point it at a **wxO agent** via an **Extension**.
2. Wire the 4 pieces: endpoint (server in the spec), OpenAPI spec (with first-GET default params so it's testable), auth (**OAuth 2.0 with an IBM IAM API key** — token exchange, no hardcoded secrets), JSONata response mapping.
3. Click the button → confirm the agent answers → and confirm the call shows up in the **wxO control plane** (that's the proof).

**Done when:** the record field fills from the *agent* (not a raw prompt), and you can see the interaction in the control plane.
**Teach back:** why is this better than the raw-prompt version?

> ⚠️ Timebox the hard parts (auth, the spec). Stuck >45 min with what-you-tried documented? Ask a mentor.
> 💡 On SaaS, the endpoint domain must be on the approved allowlist — check that first if a call is blocked.

---

## 🧪 Lab 4 — Classification (Basel) (~half day)
**Goal:** reproduce the risk-classification pattern and understand grounding.

Steps:
1. Type a risk description → trigger the classification → see ranked suggestions (Category / Sub-Category / Example + score).
2. Use **"Map to Risk"** and confirm it fills the real picklist fields.
3. Investigate: where does the taxonomy come from — the model's memory, or a provided list? Why does that matter for audit?

**Done when:** you can explain how a suggestion maps to a real field, and why grounding the taxonomy matters.
**Teach back:** what makes this defensible for a regulated bank?

---

## 📝 After all 4 labs
Write a short `WHAT-I-LEARNED.md` at the repo root — your biggest "oh, THAT's how it works" moments. That doc + your runbooks = real, visible work. Share it.

## 🔗 References
See [07-references.md](07-references.md). *(Grok-fill: exact TechZone OpenPages environment — see RESEARCH.md, prompt 4.)*
