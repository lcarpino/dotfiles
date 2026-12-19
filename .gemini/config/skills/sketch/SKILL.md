---
name: sketch
description: >-
  Draft a compact, code-first interface and call-site sketch before writing
  implementation code or a full plan. Use when invoked via /sketch or when
  locking down module boundaries and public signatures for a feature.
---

# Interface & Call-Site Sketch (`/sketch`)

Produce a compact, code-first contract (aim for <=80 lines total; no long prose narrative) and **stop for user review** before editing repository files:

1. **Seams & Dependencies Touched:** Existing modules/targets/configs affected and any new external dependencies or build/type definitions required.
2. **File Tree:** Exact files to create, modify, or delete (one short phrase per new file justifying why it cannot live in an existing module).
3. **Public Types & Signatures:** Exact public interfaces/concepts, data or wire schemas, and function/method declarations—declarations only, no private helpers or implementation bodies.
4. **End-to-End Call Site (~15 lines):** A realistic caller snippet in the target language showing how client/application code constructs and invokes the API.

Once the user approves the sketch, treat its file list and public symbols as a strict surface-area whitelist during implementation.
