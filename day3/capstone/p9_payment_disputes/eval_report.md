# Evaluation report — Capstone #9 Payments Dispute & Chargeback Resolution Agent
Run 12 Dec 2026 11:52 · model calls 22 · tokens 11483 · ≈ 0.0065 USD

**Golden tests: 10/10 passed** · bonus 1/1

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | yes | 4402 | - |
| T2 | flow | ✅ | no | 3314 | - |
| T3 | flow | ✅ | no | 3463 | - |
| T4 | flow | ✅ | no | 3338 | - |
| T5 | flow | ✅ | yes | 3600 | - |
| T6 | flow | ✅ | yes | 3463 | - |
| T7 | flow | ✅ | no | 743 | - |
| T8 | flow | ✅ | no | 3 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |
| B1 | flow (bonus) | ✅ | no | 2529 | - |

Graph: 7 nodes (understand, refuse, analyse, work, guardrail, human_review, finalize), 4 conditional edges. Tools: get_case, related_transactions, policy_lookup, sla_check, find_patterns.
Diagram: graph.mmd (Mermaid).

Limitations seen in this run: (write 2-3 lines here before you present)
