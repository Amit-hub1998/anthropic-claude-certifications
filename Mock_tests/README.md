# CCAR-F Preparation Archive

Study materials and mock-exam results for the **Claude Certified Architect – Foundations (CCAR-F)** exam.

Archive created: **2026-12-30**
Exam scheduled: **2027-01-02**

---

## Exam format

| | |
|---|---|
| Items | 60 scenario-based, multiple-choice and multiple-response |
| Time | 120 minutes (~135 min seat time) |
| Pass mark | 720 scaled, on a 100–1,000 scale |
| Cost | $125 USD |
| Validity | 12 months |
| Delivery | OnVUE online proctored (Pearson VUE) |
| Guide version | v1.2, effective December 2026 |

### Domain weights

| Domain | Weight |
|---|---|
| D1 — Agentic Architecture & Orchestration | 27% |
| D2 — Tool Design & MCP Integration | 18% |
| D3 — Claude Code Configuration & Workflows | 20% |
| D4 — Prompt Engineering & Structured Output | 20% |
| D5 — Context Management & Reliability | 15% |

---

## Mock results timeline

| Date | Source | Score | % | Outcome |
|---|---|---|---|---|
| 2026-12-24 11:50 | Self-authored 70-question mock | 69 / 70 | 99% | Pass (not representative — see note) |
| 2026-12-24 12:30 | External mock | 40 / 60 | 67% | **Fail** |
| 2026-12-27 | Szymon Paluch free mock | 47 / 60 | 78% | Pass (scaled 805) |
| 2026-12-28 | Timo free mock | 46 / 60 | 77% | Pass (line 72%) |

> **Note on the self-authored mock:** written using the same framings used to study, so it measured recall of those framings rather than exam readiness. The 99% and the 67% four hours later are the same ability, measured two ways. Kept here as a record of that calibration failure.

### Domain breakdown, external mocks

| Domain | Szymon (12-27) | Timo (12-28) |
|---|---|---|
| D1 — Agentic | 88% | 81% |
| D2 — Tool Design & MCP | 100% | 82% |
| D3 — Claude Code | 67% | 75% |
| D4 — Prompt Engineering | 58% | 75% |
| D5 — Context Management | 78% | 67% |

Trajectory: D4 recovered from 58% → 75% after building the product-facts sheet. D5 became the weakest domain. Profile flattened to 67–82% with no remaining hole.

---

## Contents

```
ccar-f-prep/
├── README.md
├── exam-guide/
│   └── CCAR-F-Exam-Guide-v1.2.pdf
├── mock-results/
│   ├── 2026-12-24_1150_self-authored-mock_69-of-70.pdf
│   ├── 2026-12-24_1230_external-mock_40-of-60.pdf
│   ├── 2026-12-27_szymon-paluch-mock_47-of-60.pdf
│   └── 2026-12-28_timo-mock_46-of-60.pdf
└── study-tools/
    ├── ccarf-product-facts.html
    ├── ccarf-70q-mock.html
    └── d4-prompt-engineering-drill.html
```

File modification times are preserved at their original capture times.

---

## Study tools

Open the HTML files directly in a browser — each is self-contained, no build step.

| File | What it is |
|---|---|
| `ccarf-product-facts.html` | Reference sheet: CLI flags, permission modes, skill frontmatter, memory hierarchy, MCP contracts, structured output, select-two method, loading rules, escalation triggers, commonly invented distractor options |
| `ccarf-70q-mock.html` | Timed mock, option shuffling, per-domain breakdown, length-bias diagnostic. **Known defect:** 70 questions where the real exam has 60, and one out-of-scope prompt-caching item |
| `d4-prompt-engineering-drill.html` | 30-question D4 drill with an over-engineering-bias counter |

---

## Recurring error patterns identified

1. **Select-two: picking two options that address the same symptom.** Occurred three times. When the stem says *"each change fixes a separate problem"*, name both symptoms before reading options, then check your two picks carry different labels. Also check they can both be executed — contradictory picks appeared twice.
2. **Over-engineering.** Choosing extra machinery (a regex layer, a sentiment classifier, a router model, fine-tuning) over a built-in mechanism.
3. **Overriding stem constraints.** Ignoring a stated budget, a stated technique, or a reported complaint and solving a different problem.
4. **Prompting where enforcement is required.** When a rule must hold every time (regulatory, financial, safety), the answer is a deterministic check in code, not stronger wording or examples.

---

## Licensing note

The exam guide in `exam-guide/` is Anthropic's copyrighted document, and the Szymon Paluch and Timo mocks are third-party practice products. They are included here for personal reference only. **Remove both folders before making this repository public.** Self-authored material and personal score reports are unaffected.
