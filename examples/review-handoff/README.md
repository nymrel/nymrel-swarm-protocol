# Nymrel Review Handoff

**Get a second agent's review back without losing track of the work.**

Open [index.html](./index.html) in any modern browser. No installation, account, build, or network is required. This is a fictional interaction sample: it does not run Codex or Claude, access a repository, or send any data.

## Try it without coaching

1. Send the sample review. Before you proceed, say whether anyone has actually picked it up.
2. Simulate a stalled handoff. Recover it and check that the history shows the first attempt and the retry.
3. Accept the task, read the review, and acknowledge it. Say what action, if any, the repository took.

## First real test, after the transport is verified

Use one throwaway repository and a fixed, harmless formatting example. The operator confirms exactly which revision and small input the reviewer may see. Use the team's already available Codex and Claude sessions; the reviewer returns findings and evidence but does not write, approve, merge or deploy. Avoid transcript syncing, customer code and credentials in the first trial. Do not use Envelope v2 as authenticated proof or existing leases as a production security boundary; see [known limits](../../README.md#current-protocol-limits).

Bind one task ID to the selected revision, explicit reviewer acceptance, completed result and human acknowledgment. Separate queued from accepted and report a timeout honestly. Retry the same task with a new attempt number; suppress results from older attempts and verify there is only one accepted result. Never start a second write, treat a reviewer receipt as GitHub approval, or silently switch to a paid API.

## Decision test

Start with five outside builders who already use both tools, once the isolated real path is verified and participants agree to the test. Track anonymously or with consent only: first unassisted result, elapsed time, stalls and recovery, and another successful handoff within seven days. Proposed threshold for expanding beyond the trial: at least four of five finish an unassisted handoff and at least three return. Signups, stars and this example do not count as successful handoffs.

Research: [Agent Relay's onboarding](https://agentrelay.com/docs/agents) demonstrates setup in tools users already know. Its [case studies](https://agentrelay.com/case-studies) show how it tells an outside-user story, not a result for Nymrel. Our proposed test emphasizes one reviewable result, a durable attempt history and a clear human decision rather than generic chat.
