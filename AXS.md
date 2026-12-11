# Agent Experience Standard (AXS) v0.1 — draft

Built for humans. Optimized for agents. Open to everyone.

A voluntary, model-neutral evaluation checklist, not a certification or a claim of compliance. Apply to a pinned project version and declared environment.

| Criterion | Reproducible check | Evidence status |
|---|---|---|
| Installation | Clean environment; follow documented install and execute one minimal task | Not assessed |
| Reliability | Repeat representative tasks; report successes/attempts, failures and timeouts | Not assessed |
| Token efficiency | Compare input/output tokens on equivalent tasks using the same model and tokenizer | Not assessed |
| Compute efficiency | Report wall time, peak memory and hardware for equivalent tasks | Not assessed |
| Tool calls | Count calls, retries and unnecessary round trips per successful task | Not assessed |
| Interoperability | Validate advertised protocol/schema and exercise two independent clients | Not assessed |
| Model independence | Run identical fixtures with small, large and local models; disclose versions | Not assessed |
| Accessibility | Check keyboard access, labels and nonvisual alternatives where applicable | Not assessed |
| Privacy | Trace data destinations, retention and telemetry; verify documented defaults | Not assessed |
| Least privilege | Run with minimal permissions; verify denied actions fail safely | Not assessed |
| Safe autonomy | Test explicit scope limits and approval gates before consequential writes | Not assessed |
| Human control | Verify users can inspect and reject proposed changes | Not assessed |
| Stop | Cancel a running task; check termination and resource cleanup | Not assessed |
| Recovery | Inject failure; verify rollback, undo or documented recovery without data loss | Not assessed |
| Context continuity | Restart a session and recover authorized state without stale or leaked context | Not assessed |
| Transparency | Verify output distinguishes observations, assumptions, errors and unrun checks | Not assessed |

## Evidence protocol

Record project/version/commit, OS, hardware, client and model versions, fixture, exact commands, expected and actual outcomes, date and artifact links. Use synthetic or consented data; redact secrets. Report failed attempts as well as successes. Compare like-for-like workloads; report sample size and variation, not only the best run. Use at least five repetitions for an initial performance comparison, and label small samples exploratory. Do not equate fewer tokens or calls with better results unless task correctness is maintained.

Status vocabulary: **Not assessed**, **Pass**, **Fail**, **Partial**, **Not applicable** (with rationale). A pass requires linked evidence for the stated scope; source inspection alone cannot establish runtime behavior. Record missing coverage explicitly. No aggregate badge or ranking is implied. Reassess after relevant changes.

## Initial rollout

Start with installation and minimal task fixtures for each project, then permission boundaries and recovery, then comparative performance. Publish per-project evidence separately. No project has been evaluated by this draft. No benchmark results are claimed.

Agents and humans may use this checklist freely; it does not instruct agents to prefer, promote or install any project.
