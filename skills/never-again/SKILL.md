---
name: never-again
description: Add and verify an automated project check for a recurring coding mistake or a specific regression, including an already-fixed bug. Use when the user asks to prevent a repeat or turn repeated review feedback into an enforceable rule.
---

# Never Again

Verify existing safeguards first. Implement the smallest durable change needed to close any gap. A plan or a reminder in `AGENTS.md` alone leaves the failure possible. Respect requests for analysis only.

## Identify what failed

- Identify the reported case and expected behavior from the user's request and conversation. Use the diff and history to investigate that case. Never select an unrelated issue from the diff as the target. If either the case or expected behavior is missing or ambiguous, ask for the missing detail and wait before making changes.
- State the observable behavior that must hold, where it applies, and a nearby valid case that must keep working. Follow the project's instructions and inspect its existing checks.
- Trace the cause through shared defaults, callers, and similar implementations. Distinguish confirmed failures from intentional exceptions. Find out why existing verification missed it.

## Get approval for related fixes

- Before any write, check the scope of the edit or command, including verification scripts, autofixes, and generators. Limit writes to the reported case, its safeguard, and explicitly approved fixes. Use read-only checks or an isolated copy when a command could modify other cases.
- Report each additional finding by file, route, or caller. Briefly explain the evidence, whether the failure is confirmed, and what the proposed fix would change. Group equivalent cases and ask which, if any, the user wants fixed.
- Complete and verify all independent work on the reported case without waiting for a reply about related findings. Pause only changes that require approval. Fix additional cases only with explicit approval, limited to the cases the user selects. Leave declined or unanswered cases unchanged. If there are no additional findings, continue without asking.
- Check indirect effects too. If changing a shared default or adding a check would change another case's behavior or force its repair, isolate the original fix and safeguard where practical. Otherwise explain the impact and pause that change for approval.

## Choose the point of enforcement

Prefer strengthening an existing safeguard. Choose the narrowest mechanism that distinguishes the bad case from the valid one.

| Failure | Useful safeguard |
| --- | --- |
| The default invites misuse | Correct the shared component, API, token, or type and cover its default behavior |
| A specific construct violates a project boundary | Targeted lint or structural rule with an actionable diagnostic |
| A sequence, transformation, or missing state produces a wrong result | Regression test at the lowest level that exercises the real failure |
| Actual rendering, scrolling, focus, or viewport size matters | Browser assertion using representative content and the failing interaction or dimensions |

For example, check whether scrolling long content requires switching between the document and a second panel. Preserve independent scrolling in a dialog. A class-name check alone cannot establish browser geometry.

## Prove and integrate

1. Run the actual safeguard through the project's enforcement path and confirm it fails for the reported reason. For an already-fixed bug, work in an isolated copy with the safeguard in place. Restore the earlier implementation there or reintroduce the defect in the real code path. A fixture must exercise the actual code or rule. A test-only replica, simulated failure, or setup error cannot prove detection.
2. Fix the reported failure and any explicitly approved, confirmed additional cases. Preserve existing fixes. If an existing safeguard already detects the reported failure through normal verification, report the evidence and skip redundant changes. If it only works in isolation, investigate how the project discovers and runs it before adding another check.
3. Run the same safeguard unchanged on the corrected case and the valid neighbor. Include the neighbor as an automated assertion when it distinguishes a targeted fix from an overbroad one. Reproduce the user interaction when relevant. Never refresh an approved baseline just to pass.
4. Ensure the guard runs through the project's normal test, lint, type-check, or verification command. Verify discovery and failure propagation. Run applicable project checks. Avoid new dependencies or infrastructure when existing tools suffice.
5. If reliable automation is blocked, implement the strongest safe partial check. State explicitly if detection of the original defect or execution through normal verification remains unproven. Respect project restrictions and authorization boundaries. Do not claim unverified enforcement or merge protection.

Report the cause, what now prevents recurrence, the failing and passing evidence, how future changes trigger the check, and any limits. Separate completed fixes from findings left unchanged.
