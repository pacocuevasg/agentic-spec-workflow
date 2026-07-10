# Agentic Spec Workflow

**A role-based workflow for directing AI coding agents to produce verified, production-quality software.**

AI coding agents write code fast. The hard problem is *trusting* what they produce. This repo documents the workflow I use to direct agents (Claude, Devin, and similar) on real production work: detailed specifications in, artifact-mediated handoffs between specialized roles, and independent audits before anything expensive or irreversible happens.

The core insight: **an agent should never grade its own homework.** The same separation-of-duties logic that applies to human engineering organizations applies to multi-agent systems — and it catches real design flaws before they become costly training runs or production incidents.

## The roles

```
             spec                artifacts                 audit report
  YOU ────────────▶ BUILDER ────────────────▶ AUDITOR ────────────────▶ YOU
 (technical         (implements               (independent:             (gate:
  direction)         to spec,                  verifies claims          proceed /
                     produces                  against evidence,        rework /
                     evidence)                 tries to refute)         escalate)
                                                     │
                                              DOCUMENTER
                                              (records decisions
                                               + evidence trail)
```

- **Builder** — implements exactly what the spec says, and produces *evidence artifacts* (logs, test output, sample results) alongside the code. No self-certification: "it works" is a claim, artifacts are proof.
- **Independent auditor** — a *separate agent session with no shared context* with the builder. Receives the spec and the artifacts, not the builder's narrative. Its job is to refute: check claims against evidence, re-run what is reproducible, and report discrepancies.
- **Documenter** — turns the decision, its alternatives, and its evidence into a permanent record. Six months later, "why is it built this way?" has an answer with receipts.

## The handoff rule

Roles communicate **only through artifacts** — specs, code, logs, reports — never through conversational context. This is what makes the audit independent: an auditor that reads the builder's reasoning inherits the builder's blind spots.

## The gates

Nothing expensive happens without passing a gate defined *in advance*:

1. **Spec gate** — no building until the spec has acceptance criteria and an out-of-scope list.
2. **Audit gate** — no training runs, deployments, or data migrations until the auditor's report is clean or the discrepancies are consciously accepted.
3. **Evidence gate** — no claim enters documentation without a reproducible artifact behind it.

In practice, the audit gate is where the value shows up: on my production work, independent audits have caught design flaws — wrong data assumptions, silent metric bugs, misread requirements — *before* GPU-hours were spent on them.

## Templates

| Template | Purpose |
| --- | --- |
| [`templates/technical-spec.md`](templates/technical-spec.md) | What the builder receives: objective, constraints, interfaces, acceptance criteria, out-of-scope |
| [`templates/audit-report.md`](templates/audit-report.md) | What the auditor produces: claims vs evidence, reproduction results, verdict |
| [`templates/decision-record.md`](templates/decision-record.md) | What the documenter produces: decision, alternatives, evidence trail |

Use them verbatim or adapt them — the structure is the point, not the wording.

## Related

- [`leak-free-ml-evaluation`](https://github.com/pacocuevasg/leak-free-ml-evaluation) — the evaluation methodology that plugs into the audit gate for ML work.

## License

MIT
