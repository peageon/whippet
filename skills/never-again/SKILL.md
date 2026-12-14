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

If existing checks leave a gap, consider these options in order. Choose the first that reliably separates the reported failure from the valid case and fits the approved scope. Prefer strengthening an existing safeguard. Skip options that require unrelated refactoring or changes to unapproved callers.

1. **Architecture and APIs.** Remove the opportunity for error. Give duplicated state one owner, make the safe behavior the default, or remove an unsafe path.
2. **Types.** Express the constraint so the compiler rejects invalid states or calls while accepting valid ones.
3. **Lint or CI checks.** When a specific pattern identifies the mistake, flag it with a diagnostic that explains how to fix it.
4. **Regression tests.** When correctness depends on runtime behavior, test the smallest real path that exposes the failure. Use a browser with representative content and viewport dimensions for layout or interaction bugs.
5. **Documentation.** Reserve written guidance for judgment calls that automation cannot settle. Treat any remaining gap as unverified.

For example, a class-name check cannot tell whether reading a long page requires switching between two scroll areas. Exercise scrolling in the browser and verify that a dialog can still scroll independently.

## Prove and integrate

1. Reproduce the reported mistake through the project's enforcement path and verify the exact failure. For an already-fixed bug, use an isolated copy.
   - If an API or type prevents the mistake, try the original misuse against the new interface and confirm it rejects that misuse for the intended reason.
   - For lint rules and tests, run the check against the offending code. If already fixed, restore the earlier implementation or reintroduce the defect in the real code path while keeping the check in place. For a changed default, exercise the real caller.
   - A fixture must exercise the actual code or rule. A test-only replica, simulated failure, or setup error cannot prove detection.
2. Fix the reported failure and any explicitly approved, confirmed additional cases. Preserve existing fixes. If an existing safeguard already detects the reported failure through normal verification, report the evidence and skip redundant changes. If it only works in isolation, investigate how the project discovers and runs it before adding another check.
3. Run the same safeguard unchanged on the corrected case and the valid neighbor. Include the neighbor as an automated assertion when it distinguishes a targeted fix from an overbroad one. Reproduce the user interaction when relevant. Never refresh an approved baseline just to pass.
4. Ensure the guard runs through the project's normal test, lint, type-check, or verification command. Verify discovery and failure propagation. Run applicable project checks. Avoid new dependencies or infrastructure when existing tools suffice.
5. If reliable automation is blocked, implement the strongest safe partial check. State explicitly if detection of the original defect or execution through normal verification remains unproven. Respect project restrictions and authorization boundaries. Do not claim unverified enforcement or merge protection.

Report the cause, what now prevents recurrence, the failing and passing evidence, how future changes trigger the check, and any limits. Separate completed fixes from findings left unchanged.
