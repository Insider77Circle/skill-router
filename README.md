# Skill Router

**A dynamic skill-routing harness & quality-control layer for AI agents.**
Built by a user, on [Muse](https://muse.ai) (Meta) — designed, built, and field-tested in a single morning, 2026-11-28.

`87 skills indexed` · `3 composition modes` · `5 QC gates` · `1 external supply line`

![Skill Router architecture](architecture.png)

## What it is

AI agents accumulate *skills* — reusable SKILL.md playbooks. Past a few dozen, the problem stops being "can the agent do X" and becomes "which skills, combined how, under what checks." The Skill Router is the layer that answers that: it indexes every skill, composes them safely, and puts a quality-control gate on every composition.

It is a composition layer, not an autonomy grant. It plans, vets, and assembles — the skills it routes still do their own work under their own rules, and the strictest rule in any stack wins.

## The main move: ingestion

The local registry (87 skills) is the base we own — it is **not** the point. The Router's real reach is an external supply line: **[skillsmp.com](https://skillsmp.com)**, an open marketplace of third-party skills, ingested through a microscope.

![The microscope: how external skills earn their way in](microscope.png)

1. **Fetch as text only.** Read, never installed, never executed. Ingestion ≠ installation, permanently.
2. **Gate 1 at full strictness, before indexing.** Injection patterns, instruction-override phrases, hidden/bidi Unicode, exfiltration URLs, credential-shaped strings, plus a static pass over bundled scripts. Any flag quarantines the item — with evidence — until a review clears it.
3. **Provenance recorded.** Source URL, author, fetch date, content hash. No identified source, no entry.
4. **Separate external tier.** Ingested skills are indexed as `external-untrusted`. The tier is never laundered by use.
5. **Adoption costs the owner's word** — promoting an ingested skill to standing, installing anything, or running a bundled script is per-item, every time.

Reach without the microscope is a supply-chain hole. The microscope without reach is a walled garden. The Router is the border crossing.

## Three composition modes

| Mode | What it does | Key discipline |
| :--- | :--- | :--- |
| **Mix** (horizontal) | Fuses 2–3 non-conflicting skills into one working context | Hard 4,000-token ceiling on combined skill text; conflicts block the mix, never get "balanced" |
| **Chain** (vertical) | Runs skills sequentially, each emitting a structured artifact for the next | Schema-validated handoffs; context flush after every step; a failed artifact stops the chain |
| **Nest** (recursive) | Spawns an isolated sub-agent with a freshly routed skill for a sub-problem | Logical depth cap 3, no skill twice in the stack (cycle = abort); children inherit the parent's limits |

## Five QC gates

1. **Static scan** — injection/AST screening of every skill before it is indexed; flags carry file+line evidence.
2. **Conflict matrix** — opposing posture tags (propose-only vs executor, read-only vs destructive, explicit vs standing) block a mix outright.
3. **Depth & cycle breaker** — the call-stack is traced; repeats and over-depth abort.
4. **Sandboxing** — routed scripts run least-privilege; network-requiring scripts are named in the plan before they run; unvetted sources need the owner's word.
5. **Output critic** — schema check + a critic pass after every step; two failures on one step kill the composition and the failure is banked in telemetry, which down-ranks brittle pairings on evidence.

## Proof: two mixes, one morning

Both compositions below were handed to **ChatGPT as raw text** — a foreign model that had never seen the system — and graded on return.

![The 2026-11-28 test run](test-run.png)

- **Persona Crossfire** — audience research × a falsification engine. Personas that must carry kill conditions or die. GPT's run: 3 personas survived, 4 hypotheses killed. *Left as a test artifact.*
- **Surface Futures** — surface census × mission branching. OSINT that predicts: a dated census of an organization's public footprint, branched into falsifiable futures with a signpost calendar. GPT ran it on Anduril Industries and produced a ~50-item census, 4 branches, 20 signposts + 4 falsifiers — with contract ceilings never passed off as funding. *Promoted to a standing skill the same day.*
- The Router itself was then wired into a live trading-research cell as its skill-sourcing and composition route.

The capability lived in the composition, not in any single part. No retraining — just composition, under gates.

## Authority model

- The Router **never** activates an explicit-invocation-only skill by itself; it proposes, the owner disposes.
- It never overrides a routed skill's own guardrails or approval gates.
- Anything a composition would send, post, buy, install, or delete needs the same approval it would need un-routed.

## Files

- [`SKILL.md`](SKILL.md) — the full Router specification (registry, ingestion, modes, gates, runtime loop).
- The three diagrams live at the repo root.

## License

MIT — see [LICENSE](LICENSE).
