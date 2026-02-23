---
type: moc
status: active
tags: [context-engineering, roadmap, learning]
---

# Context Engineering Learning Roadmap

A structured study path through 13 Agent Skills for Context Engineering.

## Dependency Map

```
Tier 1: Foundation (start here)
├── Context Fundamentals ─────────┐
└── Context Degradation ──────────┤
                                  │
Tier 2: Architecture (requires Tier 1)
├── Multi-Agent Patterns ─────────┤
├── Memory Systems ───────────────┤
├── Tool Design ──────────────────┤
├── Filesystem Context ───────────┤
└── Hosted Agents ────────────────┤
                                  │
Tier 3: Operations (requires Tier 2)
├── Context Compression ──────────┤
├── Context Optimization ─────────┤
├── Evaluation ───────────────────┤
└── Advanced Evaluation ──────────┤
                                  │
Tier 4: Methodology (requires all above)
├── Project Development ──────────┤
└── BDI Mental States ────────────┘
```

## Progress Tracker

| #   | Skill                    | Tier         | Status     | Confidence | Last Reviewed | Study Notes                                                                  |
| --- | ------------------------ | ------------ | ---------- | ---------- | ------------- | ---------------------------------------------------------------------------- |
| 1   | [[Context Fundamentals]] | Foundation   | `reviewed` | 4          | 2026-02-23    | [[02_Areas/Study-Practice/2026-02-23-study-context-fundamentals|study note]] |
| 2   | [[Context Degradation]]  | Foundation   | `reviewed` | 5          | 2026-02-23    | [[02_Areas/Study-Practice/2026-02-23-study-context-degradation\|study note]] |
| 3   | [[Multi-Agent Patterns]] | Architecture | `unread`   | -          | -             |                                                                              |
| 4   | [[Memory Systems]]       | Architecture | `unread`   | -          | -             |                                                                              |
| 5   | [[Tool Design]]          | Architecture | `unread`   | -          | -             |                                                                              |
| 6   | [[Filesystem Context]]   | Architecture | `unread`   | -          | -             |                                                                              |
| 7   | [[Hosted Agents]]        | Architecture | `unread`   | -          | -             |                                                                              |
| 8   | [[Context Compression]]  | Operations   | `unread`   | -          | -             |                                                                              |
| 9   | [[Context Optimization]] | Operations   | `unread`   | -          | -             |                                                                              |
| 10  | [[Evaluation]]           | Operations   | `unread`   | -          | -             |                                                                              |
| 11  | [[Advanced Evaluation]]  | Operations   | `unread`   | -          | -             |                                                                              |
| 12  | [[Project Development]]  | Methodology  | `unread`   | -          | -             |                                                                              |
| 13  | [[BDI Mental States]]    | Methodology  | `unread`   | -          | -             |                                                                              |

### Status Legend

- `unread` — Haven't started
- `reading` — Currently studying
- `reviewed` — Read through, needs practice
- `practiced` — Applied in exercises
- `mastered` — Can teach to others

### Confidence Scale

- 1: Heard of it
- 2: Can explain basics
- 3: Can apply with reference
- 4: Can apply from memory
- 5: Can teach & extend

## Study Order Recommendation

### Week 1-2: Foundation
1. **Context Fundamentals** — Start here. Core mental model for everything.
2. **Context Degradation** — Understand failure modes before building.

### Week 3-4: Architecture
3. **Multi-Agent Patterns** — How agents collaborate.
4. **Memory Systems** — Persistence across sessions.
5. **Tool Design** — Agent-tool interface patterns.
6. **Filesystem Context** — File-based context strategies.
7. **Hosted Agents** — Cloud-deployed agent infrastructure.

### Week 5-6: Operations
8. **Context Compression** — Fit more signal into limited windows.
9. **Context Optimization** — Maximize context effectiveness.
10. **Evaluation** — Measure what matters.
11. **Advanced Evaluation** — LLM-as-judge, bias mitigation.

### Week 7-8: Methodology
12. **Project Development** — End-to-end project patterns.
13. **BDI Mental States** — Belief-Desire-Intention modeling for agents.

## Case Studies & Reference Docs

After completing each tier, explore:

- [[How Skills Built This]] — How the digital-brain-skill was built using these skills
- [[Skills Mapping]] — Mapping skills to real implementation
- [[Compression Research]] — Deep dive into compression techniques
- [[Vercel Case Study]] — Real-world tool reduction case study
- [[Agent Skills Spec]] — Formal skill specification
- [[Claude Research]] — Research on Claude's capabilities

## Links

### Project
- [[01_Projects/Learning-Context-Engineering/Progress Log|Progress Log]]

### Resources
- [[Context Engineering Overview|Source Repo Overview]]
- [[Root Skill Definition|Root SKILL.md]]
- [[Skill Template|Template for new skills]]
