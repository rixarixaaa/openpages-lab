# 01 · The Object Model

> **Goal:** understand how OpenPages is actually built — objects, fields, views, and workflows — so nothing on screen is a mystery.

---

## 1. Everything is an Object

OpenPages is built from **object types** (think: tables/record types). The common GRC ones:

| Object | What it represents |
|---|---|
| **Risk** | Something that could go wrong (our AI buttons live here) |
| **Control** | A safeguard that mitigates a risk |
| **Issue** | A problem found (e.g. a failed control) |
| **Policy / Procedure** | The rules |
| **Process** | A business process being assessed |
| **KRI / KPI / Metric** | Measurements |

Each object has a **parent/child** structure and **relationships** to other objects (a Risk is mitigated by Controls, raised as Issues, etc.). That relationship graph *is* the GRC model.

## 2. Fields

A field = a piece of data on an object. Example fields on a **Risk**: `Description`, `Risk Category`, `Inherent Risk`, `Residual Risk`, `Additional Description`.

- Fields can be **text, numeric, picklist (enumerated), date, or relationship** fields.
- **Picklists matter for AI:** when an AI suggests a Risk Category, it has to map to a *real picklist value* that exists on the field (remember the "Map to Risk" behavior). AI suggestion ↔ actual field value must line up.

## 3. Views — what the user sees

A **View** controls *what information is displayed and how the user interacts* with an object. Key view types:

| View type | Used for |
|---|---|
| **Grid View** | Lists of records (a table) |
| **Task View** | Working a single record through a task |
| **Creation View** | The "New X" form |
| **Report View** | Reporting layouts |

**View resolution** (important): which view a user gets is decided by **profile + workflow stage + priority**. The same object can show different views to different people at different stages.

**AI tie-in:** to use a Custom ML Model, an admin configures a **Task or Report View** containing the fields the model should process. *Except for chart relationship fields, all object fields and relationship fields in the view are sent to the model as input.* That's how the model "sees" the record.

## 4. Workflows

A **workflow** moves a record through **stages** (e.g. Draft → Review → Approved), with rules about who can do what at each stage.

New AI-era workflow powers (9.2.x):
- An **"Associate objects"** operation can auto-create relationships between the current object and others based on conditions.
- Workflows can automate **AI-powered actions** — e.g. creating and linking related GRC records as part of the process.

This is where governance *gates* live — the "human approves before it advances" logic (e.g. an analyst must approve before promotion). Keep this in mind: **AI suggests, the workflow + human decide.**

---

## ✅ Teach it back
1. Name 4 object types and how they relate.
2. What decides which **view** a user sees?
3. How does a Custom ML Model "see" a record's data? *(hint: the fields in the configured view)*
4. Why do picklist fields matter for AI suggestions?

## 📝 Your turn
In `NOTES.md`: pick one real Risk in your environment. Write down its object type, 3 of its fields (and their types), which view you're looking at, and what workflow stage it's in. Being able to *name what you're looking at* = you own this.

## 🔗 References
- [Views — IBM Docs](https://www.ibm.com/docs/en/openpages/9.1.x?topic=guide-views)
- [Adding a model view — IBM Docs](https://www.ibm.com/docs/en/openpages/9.2.x?topic=models-adding-model-view)
