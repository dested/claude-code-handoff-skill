---
name: handoff
description: >-
  Analyze a codebase and write (or refresh) its technical handoff documentation —
  a deep, human-readable README/overview aimed at a new maintainer, plus the
  supporting doc set (a terse navigation map, a run/scale/deploy runbook, focused
  design notes for cross-cutting risks, and an honest next-steps roadmap). Use
  when the user asks to "document this project", "write a handoff doc", "make a
  detailed README", "onboard a new maintainer", "explain how this whole thing
  works", or to create/update an architecture/overview doc. Complements the
  cliffnotes skill: cliffnotes is the dense index; this is the narrative that
  teaches someone the system.
---

# Handoff

Produce documentation that lets a competent engineer who has **never seen the
project** understand it, run it, and safely change it — without reading the whole
tree or asking the original author. The centerpiece is a **deep, human-readable,
technically dense README** (the "handoff doc"). Around it sits a small, linked doc
set.

The output is not a summary. It is a teaching document grounded in the actual code:
every architectural claim is something you verified by reading the file, not guessed
from names.

---

## 0. The doc set (what you're producing)

Think of it as one front door (the README) plus specialized docs it links to. Don't
create all of them mechanically — create what the project warrants (§5).

| doc | role | when |
| --- | --- | --- |
| **`README.md`** | The handoff. Narrative + technical: what it is, how it's built, **how the servers/processes work**, end-to-end flows, conventions, status, **roadmap**. The thing you read first. | Always. |
| **`cliffnotes.md`** | The dense map: annotated tree + "concept → file" table + gotchas. Terse, for fast lookup. | Use the **cliffnotes skill** to create/maintain it. The README links to it; don't duplicate it. |
| **`ui.md`** | Visual-language source of truth (tokens, components, don'ts). | UI projects only (cliffnotes skill owns it). |
| **runbook** (e.g. `pickup.md`, `RUNBOOK.md`) | "I'm picking this up cold — what do I run?" Ordered steps: local → test → scale → deploy. | When running/deploying is non-trivial (multi-service, infra, env setup). |
| **design notes** (e.g. `INTEGRITY.md`, `MOBILE.md`, `SECURITY.md`) | One focused concern that's too big for the README and is often **not built yet** — a risk, an invariant, a planned subsystem. | One per genuinely separable cross-cutting concern. Mark clearly if it's a design note vs. built. |

The README is the index for all of them — every other doc is linked from it (and
from cliffnotes).

---

## 1. Analyze the project FIRST (don't write from names)

You cannot write a faithful handoff from the directory listing. Read code. Budget
most of your effort here. Target the **load-bearing** files, sampling representative
ones — you don't need every file, you need the spine.

Read, roughly in this order:

1. **Manifest & config** — `package.json`/`pyproject.toml`/`go.mod`/`Cargo.toml`,
   build config, `.env.example`, Dockerfiles, `render.yaml`/`fly.toml`/k8s/CI. These
   tell you the **stack, the scripts, the processes, and the deploy shape**.
2. **Entry points & process boundaries** — the server entry(ies), worker/cron/queue
   entries, the client entry. **A project is often several processes** (web + worker
   + scheduler + db + cache). Identify each: its file, its port, its job, what it
   shares. This is usually the single most valuable thing the README will explain.
3. **Routing / API surface** — how requests map to handlers; the route table; the
   message/RPC protocol if there's realtime.
4. **The data model** — schema/migrations/ORM models; the core domain types.
5. **The core domain logic** — find the "engine"/"core"/"domain" of the app (the part
   that would survive a rewrite of everything around it) and understand its
   invariants (purity? determinism? a state machine?).
6. **The real flows** — trace at least one request **end to end across processes**
   (e.g. "user signs in", "a job runs", "a game tick happens"). This is what turns a
   file list into understanding.
7. **Existing docs & comments** — read any current README/cliffnotes/ADRs and the
   comments in the hot files; harvest the hard-won gotchas. But **verify** them —
   existing docs are often stale (flag staleness as a finding).

As you read, keep a running list of: **invariants/hard rules**, **gotchas/footguns**,
**what's built vs. stubbed vs. aspirational**, and **risks/gaps** (these seed the
design notes and roadmap). Prefer the repo's own search/index tools; for a large
unfamiliar tree, an `Explore`-style read-only sweep is a good way to map subsystems
fast before you commit to the spine.

> Ground rule: if you didn't read the file, don't assert how it works. "Probably"
> belongs in a question to the user, not in a handoff doc.

---

## 2. Write the README (the handoff) — structure

Use `readme-template.md` in this skill folder as the scaffold and **adapt it** to the
project. Not every section applies (a library has no "how the servers work"; a CLI
has no SSR). Keep the ones that carry weight; cut the rest. Typical spine:

1. **One-line what + a short "what it is"** — the problem it solves, in plain terms.
2. **The one big idea** — the central design decision everything else follows from
   (the invariant, the architecture choice, the core abstraction). If a maintainer
   internalizes one thing, this is it.
3. **Quick start** — clone → install → run, the few commands that prove it works,
   and how to verify (typecheck/test/lint).
4. **The processes / topology** — *if multi-process*: a table (process · entry · port
   · role · what it shares) and an ASCII diagram. Explain **why** it's split.
5. **Repository layout** — annotated; every dir gets a one-line purpose. Note any
   client/server or shared-code boundaries and the import rules they imply.
6. **The subsystems** — one subsection per major part (the core/engine, the API, the
   data layer, the realtime layer, the frontend…). Explain what it does and the
   non-obvious *why*.
7. **How the servers/runtime actually work** — the deep section. Mount order, the
   tick/loop, the request lifecycle, auth, state sync, background jobs. Be concrete
   and technical.
8. **End-to-end walkthroughs** — 2–4 narrated traces of real flows across the system.
   This is where it clicks for the reader.
9. **Data & accounts / identity** — schema, auth, sessions, the guest/user model.
10. **Deploy** — point at the runbook; capture the non-obvious infra gotchas inline.
11. **Conventions & hard rules** — the numbered invariants that cause subtle bugs if
    broken. Frame each as the rule + the failure mode.
12. **Where things are** — a "change X → edit Y" index (or defer to cliffnotes).
13. **Status** — honest: built vs. partial vs. not-built, and how it was verified.
14. **Next steps / roadmap** — see §4.

Cross-link the other docs from the top (a small table) and inline where relevant.

---

## 3. Write for a human, but stay very technical

The reader is an engineer who will maintain this. Respect their time and their depth.

- **Narrative, not bullet soup.** Explain *why*, not just *what*. The code already
  says what; the doc exists for the rationale, the boundaries, and the traps.
- **Concrete and specific.** Real file names, real ports, real function names, real
  message names. `file:line`-style references where it helps. Name the actual tick
  rate, the actual timeout, the actual env var.
- **Diagrams in ASCII** for topology and flows — they survive in plain markdown.
- **Surface the scar tissue.** The "we pinned X to v4 because v5's wildcard silently
  routes to the catch-all" notes are the highest-value lines in the whole doc.
- **Be honest about quality and status.** If something is stubbed, sim-validated only,
  or never run in prod, say so plainly. A handoff that oversells is worse than none.
- **Match the repo's voice and casing.** Don't impose a house style; extend theirs.
- **Long is fine if dense.** Don't pad. But don't truncate the deep section to hit a
  length target — completeness is the point for a handoff.

---

## 4. The roadmap / next steps (don't skip this)

A handoff doc that only describes the present is half a handoff. Add a prioritized
**Next steps** section so the next maintainer knows what's unfinished and what's
risky. Derive it from the gaps you found while reading (§1), not from imagination.

- **Group and roughly priority-order** (e.g. "ship/prod-readiness", "scale & ops",
  "quality/a11y/security", "product", "engineering hygiene").
- **Each item: what + why + pointer.** Link the design note or file where the work
  lives. Use checkboxes so it doubles as a tracker.
- **Pull from the design notes.** Anything you spun out as a `DESIGN-NOTE.md` (an
  unbuilt-but-important subsystem) gets a roadmap entry pointing at it.
- **Include the unglamorous:** migrations strategy, observability, rate limiting,
  CI, a security pass, stale-doc reconciliation, retention/privacy, accessibility.
  Call out anything where the project's premise creates a latent problem (e.g. "the
  UI reads entirely through color → colorblind support is a real design task").
- **Keep it honest and maintainable:** note that finishing an item means moving it to
  Status with a verification note.

---

## 5. Decide the doc set for *this* project

- **Always** write/refresh the README handoff.
- **Always** ensure a navigation map exists — invoke the **cliffnotes skill** to
  create/update `cliffnotes.md` (and `ui.md` for UI projects). The README is the
  narrative; cliffnotes is the index. Don't duplicate the annotated tree in both —
  the README summarizes layout and links to cliffnotes for the exhaustive version.
- **Add a runbook** when local setup / testing / scaling / deploy is more than one
  command — multi-service apps, anything with infra (db, cache, queues), anything
  deployed to a PaaS/k8s.
- **Spin out a design note** for each genuinely separable cross-cutting concern,
  *especially unbuilt ones that matter*: verification/anti-cheat, mobile/PWA,
  security model, scaling plan, data migration. Mark the status banner clearly
  ("design note — not built yet"). Keep each focused; link from the README roadmap.
- For a tiny project, the README alone (with a Status + Next steps section) may be
  the whole doc set. Scale the output to the project.

---

## 6. Wire it together & keep it true

- **Link everything from the README** (a docs table near the top) and add the new
  docs to the cliffnotes docs index line so they're discoverable from the map too.
- **Replace, don't append.** If a stale README exists, rewrite it — don't bolt a new
  section onto wrong content. (Note in your summary to the user what you replaced.)
- **Verify before asserting.** Re-read the file at the point you describe it; if the
  existing docs contradict the code, the docs are stale — fix them and flag it.
- **Definition of done:** a new maintainer could read the README, run the project
  from the runbook, find any file from cliffnotes, understand the risks from the
  design notes, and know what to do next from the roadmap — without talking to you.

---

## Notes on process

- Do the analysis (§1) before writing a word of the README. The quality of the
  handoff is capped by how much of the system you actually understood.
- If the project spans more than one runtime/process, reading the infra/deploy
  config early (`render.yaml`, compose files, CI) is the fastest way to discover the
  true process topology — it's the ground truth the README §4 needs.
- When you're unsure whether something is built or aspirational, check the tests and
  the deploy config, then ask the user rather than guessing in the doc.
- This skill pairs with `cliffnotes` (map), and often with a project's own `verify` /
  `run` skills (to confirm the quick-start actually works before you document it).
