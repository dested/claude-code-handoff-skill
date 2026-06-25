<!--
README / HANDOFF TEMPLATE — adapt heavily. Delete sections that don't apply
(a library has no "how the servers work"; a CLI has no topology diagram).
Keep it grounded in code you actually read. Replace every <PLACEHOLDER>.
-->

# <Project Name>

> <One-sentence description: what it does, for whom.> <Domain / URL if any.>

This is the document to read **first** if you've never seen this project and you're
going to maintain it. It explains what it is, how it's built, how it runs, and what's
left to do. It is deliberately detailed and technical.

**Companion docs:**

| doc | what it's for |
| --- | --- |
| **`cliffnotes.md`** | Dense file-by-file map + "change X → edit Y" table. For fast lookup. |
| **`<runbook>.md`** | "Picking this up cold — what do I run?" local → test → scale → deploy. |
| **`<DESIGN-NOTE>.md`** | <focused concern — e.g. security model, scaling plan, a planned subsystem>. |
| **`ui.md`** | Visual system (tokens, components, don'ts). *(UI projects only.)* |

## Table of contents
<!-- generate to match the sections you keep -->

---

## 1. What it is
<!-- The problem, the shape of the solution, the user-facing surface. Plain language.
     If it was built in phases/passes, say what's done vs in progress. -->

## 2. The one big idea
<!-- The central design decision everything else follows from: the core invariant,
     the architecture choice, the key abstraction. The single thing to internalize.
     Spell out what it means CONCRETELY and why it pays off. -->

## 3. Quick start
```bash
<install>
<run>
```
<!-- The few commands that prove it works + how to verify (typecheck/test/lint).
     If the full stack needs more, point at the runbook. -->

## 4. The processes / topology   (multi-process projects only)
<!-- A table, then a diagram. Explain WHY it's split this way. -->

| process | entry file | port | role | shares |
| --- | --- | --- | --- | --- |
| <web> | <file> | <port> | <role> | <db/cache> |

```
<ASCII topology diagram: who talks to whom, over what>
```

## 5. Repository layout
```
<annotated tree — every dir gets a one-line purpose;
 mark any client/server/shared boundaries and the import rules they imply>
```
<!-- For the exhaustive per-file index, defer to cliffnotes.md. -->

## 6. The subsystems
<!-- One subsection per major part: the core/domain ("engine"), the API, the data
     layer, realtime, the frontend, background jobs. What it does + the non-obvious why.
     Name real files and types. -->

## 7. How the runtime/servers actually work
<!-- THE deep section. Mount order, the request lifecycle, the main loop/tick, auth,
     state sync, job scheduling, the authoritative-vs-client split. Concrete and
     technical. Call out version pins and the failure modes they prevent. -->

## 8. End-to-end walkthroughs
<!-- 2–4 narrated traces of real flows across the whole system. Where it clicks. -->

## 9. Data & identity
<!-- Schema/models, auth, sessions, guest-vs-user, where stats/state are written. -->

## 10. Deploy
<!-- Point at the runbook; capture the non-obvious infra gotchas inline
     (runtime quirks, env vars that must be set post-deploy, plan limits). -->

## 11. Conventions & hard rules (don't break these)
<!-- Numbered invariants. Each = the rule + the failure mode if violated.
     This is the distilled scar tissue; it's the most valuable section. -->

## 12. Where things are
<!-- "I want to change X → edit Y" table, or defer to cliffnotes.md. -->

## 13. Status
<!-- Honest: built / partial / stubbed / not-built, and HOW each was verified.
     Don't oversell. -->

## 14. Next steps / roadmap
<!-- Prioritized, grouped, derived from real gaps. Checkboxes. Each item: what + why
     + a pointer to the design note or file. Include the unglamorous (migrations,
     observability, rate limiting, CI, security pass, a11y, stale-doc cleanup).
     Note that finishing an item means moving it to §13 with a verification note. -->

### A. <group, e.g. Ship it / prod-readiness>
- [ ] <item> — <why> (<pointer>)

### B. <group, e.g. Scale & ops>
- [ ] <item> — <why> (<pointer>)

<!-- … more groups … -->
