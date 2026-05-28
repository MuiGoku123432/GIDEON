# GIDEON — Architecture Specification

> **Status:** Draft v0.2 — design baseline
> **Owner:** Connor Fancher
> **Last updated:** 2026-05-28
> **Scope:** The durable architecture of GIDEON, organized around a v1 framework and v2 layers. This defines boundaries, not implementation.

---

## 1. What GIDEON is

**GIDEON** — *Guided Intelligence for Discipleship, Engineering, Overland & Navigation.* The name also carries its biblical root: the warrior-judge whose victory came by deliberate subtraction (see the guiding principle below).

GIDEON is a **portable, file-based agentic framework** that runs work against any model engine, can be summoned from any client, and grows its own capabilities over time under human supervision.

It is *not* an app, a CLI, or any single product. **GIDEON is a vault of plain files plus a thin runner that operates on them through a small set of contracts.** Surfaces and engines attach to that core as swappable adapters; none of them *is* GIDEON.

### Guiding principle — "300, not 32,000"

The name is the constraint. The failure mode for a project like this is building endless scaffolding and never shipping one real workflow. So: design the **boundaries** now, build the **implementations** thin, and let **one workflow** prove the seams before expanding. The architecture is defined as much by what it leaves un-blocked as by what it builds.

---

## 2. Core principles

1. **The brain is files.** Identity, skills, memory, and logs are plain markdown in a vault. GIDEON exists as the vault whether or not a process is running.
2. **Dependencies point inward.** The core depends on small interfaces, never on a concrete engine, client, or vendor.
3. **Thin core, swappable everything.** Both the engine (what runs it) and the surface (how it's summoned) are adapters behind interfaces.
4. **Supervised growth.** GIDEON proposes changes to its own capabilities and memory; a human gate approves every one. Nothing self-modifies silently.
5. **Portable by design.** The core is engine- and client-agnostic. Portability is a property of the contracts, not of any product choice.

---

## 3. Architecture overview

```
        SURFACES (invocation)                    ENGINES (execution)
        how GIDEON is summoned                   what runs the work

   CLI / headless ──┐                          ┌─ shell-out engine
   explicit summon ─┤                          ├─ rich agent engine
   MCP server     ──┼──►  ┌───────────────┐ ◄──┤
   (hook — later) ··┤     │  GIDEON CORE  │    └─ local / offline engine
                    ┘     │ skill runner  │
                          │   + vault     │
                          └───────────────┘
                                  ▲
                          CONTRACTS (the spine)
                  engine · capability · memory · writes · audit
```

The core is a **skill runner**: *given a capability and an input, assemble context from the vault, call an engine through the Engine interface, and apply the result back to the vault.* Surfaces feed invocation in; engines carry execution out; the runner in the middle is the only thing that is GIDEON.

---

## 4. The contracts (the spine)

These are the architecture. Commit to them once; build behind them thin. Sketches are language-neutral.

**C1 — Engine interface.** The core never calls a model SDK directly. It speaks to an abstract engine:

```
Engine:
  run(request) -> result        # request = assembled prompt + messages + tools + tier hint
  capabilities() -> caps        # tool loops? subagents? streaming? max context?
```

The core asks `capabilities()` and routes accordingly. This is the engine-agnosticism mechanism: not "everything runs everywhere," but "the core adapts to whatever engine is plugged in."

**C2 — Capability format.** One markdown-with-frontmatter spec for **both skills and subagents**:

```yaml
---
name: morning-brief
kind: skill            # skill = main context | subagent = isolated, returns a summary
context: inline        # inline | isolated
tools: [obsidian, calendar]
---
<the prompt / spec body>
```

Same file, same loader, whether it runs inline or as an isolated subagent. Subagents are not special infrastructure — just `kind: subagent`.

**C3 — Memory interface.** Skills never touch the filesystem directly:

```
Memory:
  get(key) / put(note) / search(query) / relate(from, to, kind)
```

Backed by the vault (files + wikilinks) today; swappable behind this seam later without touching a skill.

**C4 — Idempotent writes.** Writing back into a note uses marked-section replacement, not append:

```
<!-- gideon:brief:start --> ...GIDEON-owned content... <!-- gideon:brief:end -->
```

Run a skill twice → one updated section, not two. A framework rule, not a per-skill choice.

**C5 — Audit everything.** Every engine run appends a structured record: skill, prompt hash, tools called, tokens, and any post-hoc human edit. One substrate that powers growth, cost control, and debugging at once.

---

## 5. The vault

GIDEON's entire brain on disk — git-versioned, viewed through Obsidian as a *lens, not a database*. GIDEON writes plain markdown; Obsidian renders the graph when opened, and need not be running.

```
~/.gideon/
├── GIDEON.md           # identity (loaded as the agent's root context)
├── skills/             # capability specs (skills + subagents, one format)
├── memory/
│   ├── notes/          # atomic evergreen notes — the linked graph
│   ├── maps/           # MOCs: hub notes connecting clusters
│   └── inbox/          # raw captures awaiting distillation
├── runs/               # append-only audit log, dated (episodic memory)
└── sources.md          # registry of connected sources (personal vault, etc.)
```

- **Separate from the personal vault.** Keeps GIDEON's exhaust out, keeps the personal vault safe from agent edits.
- **The bridge is read-mostly, write-narrow.** `sources.md` declares the personal vault as a connected source: read freely, never restructure, write back only via C4 marked sections where invited.
- **No graph DB, no embeddings — yet.** Navigation/recall is covered by wikilinks + Dataview + grep. Embeddings drop in behind the C3 `search` seam only when grep measurably strains.

---

## 6. v1 — The framework

**Goal:** GIDEON exists and does real work, end to end, on one surface, supervised by you. This is the main framework — the durable, portable core.

Includes:
- The vault (identity, skills, memory, runs).
- The skill runner and the five contracts (§4).
- Capabilities as markdown — at least **one real, working skill**.
- **Explicit invocation** — you summon it (a headless/CLI run, or a direct call to the runner). Not ambient.
- File-based memory (grep / Dataview) and the audit log (C5).
- A single engine behind the Engine interface.

**Done when:** a skill runs against your real vault, produces output, writes it back idempotently (C4), and logs the run (C5).

The portability is already baked in here — the core is file-based and engine-agnostic by construction. v1 just doesn't *exercise* that portability across many surfaces/engines yet; it proves the loop on one.

---

## 7. v2 — The layers

**Goal:** extend reach and intelligence on top of the v1 framework. Each layer is added when a real need appears, not pre-built.

- **MCP server** — wrap the same skill runner so GIDEON is summonable from any MCP client (Claude app, phone, other tools). This is the portable cross-surface unlock and the realization of "put it anywhere."
- **Additional engines** — formalize the Engine interface with more adapters (a rich engine, a local/offline one), routed by `capabilities()`.
- **Growth loops** — audit → `retro` (mine the log for patterns) → `forge` (draft a new/updated capability) → `distill` (turn episodic runs into atomic, *linked* memory notes), all behind the **human gate**. This is where learn / adapt / remember matures from "has the seams" to "actually does it."

---

## 8. Potential later (uncommitted)

Explicitly not promised. Considered only if a v1/v2 limitation makes them worth it.

- **Ambient hook** — auto-trigger when GIDEON's name is mentioned, instead of explicit summon. A convenience layer on top; pursued only if explicit invocation becomes annoying enough to justify the added machinery.
- **Voice client** — a thin layer over the MCP surface.
- **Embeddings / vector search** — behind the C3 `search` seam, only when grep strains.
- **Graph DB** — only if traversal ever becomes the primary query pattern (it isn't today).
- **Client-specific packaging** — bundling for one particular tool, written late or never.

---

## 9. Non-goals (what GIDEON is deliberately NOT)

These encode the decisions; reversing one should be conscious.

- **Not a daemon.** Ephemeral processes over a file-based brain; the OS schedules. No always-on service to babysit until something genuinely needs persistent in-memory state.
- **No bespoke UI.** Summon via MCP/CLI; inspect the brain via Obsidian, which is already the only screen needed.
- **Not glued to one vendor at the core.** Engines are adapters behind C1, never the foundation.
- **No silent self-modification.** Every capability/memory change passes the human gate.

---

## 10. Open decisions

1. **First skill's exact behavior.** `morning-brief` is the candidate; needs a precise spec — inputs read, sections written, success state.
2. **MCP tool shape (v2).** One natural-language `gideon` tool vs. typed tools per skill.
3. **`distill` policy (v2).** Trigger, how aggressively it auto-links vs. surfaces for approval, and what an atomic GIDEON note looks like.

---

*End of baseline. This document defines boundaries, not implementation. When a boundary is wrong, change it deliberately and note why.*
