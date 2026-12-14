# Two-person work plan

| Person | Branch | Work | Implementation paths |
| --- | --- | --- | --- |
| You | `feat/agent` | Agent orchestration, numbered policy, guardrails, scenario design, baseline and evaluation | `app/agent/`, `app/policy/`, `evaluation/`, `tests/agent/` |
| Teammate | `feat/backend` | PostgreSQL schema and seed/load, transactional tools, FastAPI and integration | `app/db/`, `app/tools/`, `app/api/`, `scripts/`, `tests/backend/`, dependency and environment files |

You own the interface notes and evaluation report. Your teammate owns the API reference, data model and runbook. Review changes to shared contracts together. If the coordinator adds a third teammate, assign them API, integration and the evaluation harness.

## Confirm at kickoff

| Topic | Working assumption | Confirm |
| --- | --- | --- |
| Entry | Three participants. Starter-based repository registered by 10:15 with reviewer access. | Team assignment, starter URL, form and access |
| Data | The Track C handout calls for team-generated data and a team-sealed test set. The general guide describes organizer-provided data and a 17:00 holdout release. | Which procedure applies |
| Stack | Python, FastAPI, PostgreSQL, Pytest and Docker Compose where useful | Model access and starter versions |
| Changes | Numbered policy and an adaptable data layer | Kickoff policy changes, new data requirement, refund limit and prediction format |

See the organizer's Track C handout, pp. 1–5, and the general guide's participation, Track C and submission sections. Update this table when decisions are confirmed.

## Proposed interfaces

- **API → agent.** `resolve(case)` accepts a case ID, a customer ID from request context and conversation turns. Return an action, amount in integer minor units (zero for no movement), escalation flag, policy rule ID when applicable, reason, customer reply and tool-call trace. Use the starter template's shapes where prescribed.
- **Agent → reads.** `find_orders(customer_id, order_hint)` returns matching authorized orders and purchase facts. `get_shipment_status(customer_id, order_id)` returns shipment and dispatch facts. An ambiguous order or item produces a clarification request.
- **Agent → writes.** Refund, replacement, pre-dispatch address change and escalation accept validated inputs and case context. Use stable idempotency keys and typed outcomes such as succeeded, already applied, ineligible, missing and error.
- **Write guarantees.** Verify eligibility and refund limits using authoritative records. Store a successful write and its audit entry in one transaction. Record all tool calls, including denials. Check duplicate retries, cumulative amounts, approval thresholds and address-change timing. Treat customer text as untrusted input.
- **Mocks.** Agree on sample IDs and results for delivered, dispatched, missing, ambiguous and previously refunded cases. The agent runs with fake tools. The API runs with a fake resolver while database tests call real tools directly.

## Day plan

| Checkpoint | Finish |
| --- | --- |
| First 30 minutes | Confirm team, policy updates and the official starter. Freeze interface shapes and decide how to seal the holdout before tuning. |
| By 10:15 | Submit the official repository link and verify reviewer access under the confirmed rules. |
| Next 60–90 minutes | Run lookup through mock tools and prove the API and seeded database separately. Connect a single read-only scenario as soon as both work. |
| Early afternoon | Connect one eligible refund. Test its audit trail, retry, limits and denied cases. Add remaining actions and run baseline and dev evaluation. |
| By 15:30 | Run end-to-end tests, including tool failure, pressure or hidden instructions, and mid-conversation changes. Capture query plans. |
| By 16:30 | Verify setup from a fresh clone. Finish docs and freeze the approach before scoring on the holdout. |
| By 17:15 | Follow the confirmed test procedure, commit predictions and verify the submission. Leave time before the 18:00 code freeze. |

## Git workflow

In the official repo, start from the current main. Run only your assigned branch command.

```sh
git switch main
git pull --ff-only origin main
# You
git switch -c feat/agent
# Teammate, from their own checkout
git switch -c feat/backend
```

Stage only your own files. For example, after creating the agent and its tests:

```sh
git add app/agent app/policy tests/agent
git commit -m "Add agent policy checks and mock tool tests"
git push -u origin feat/agent
```

Use your own GitHub account and a linked commit email. Open a PR into main with test commands and any contract changes. Review each other's PRs and use merge commits to preserve individual history. On your feature branch, use `git fetch origin` then `git merge origin/main` after a teammate's changes land. Rerun the smoke test before merging.

## Submission checklist

- [ ] Confirm the team, starter repo and data rules. Apply kickoff changes.
- [ ] Under the Track C handout, target about 50,000 synthetic customers and 200,000 orders with related records, about 120 labelled dev scenarios and at least 50 additional labelled scenarios sealed before tuning. Commit the split script and seed.
- [ ] Document the numbered policy and tools. Cover lookup, clarification, refunds, replacement, address changes, denial and escalation.
- [ ] Make schema, data generation/load and index migrations reproducible. Include before/after query plans on full-size synthetic history and explain PostgreSQL, index and partition choices.
- [ ] Verify actual database state during evaluation. Compare a baseline and agent on dev data. Score exact match on action, amount and escalation and count any unauthorized refund as incorrect. Commit holdout predictions in the template format.
- [ ] Verify fresh-clone setup, pinned dependencies, example environment configuration, documented API, health and version endpoints, smoke tests and refund-limit tests.
- [ ] Finish README, architecture, data model, API reference, evaluation and error analysis, runbook, known limitations, DATA.md and AI_USAGE.md. Record three actual AI errors and how they were caught.
- [ ] Verify contributions from every member, final main commit before 18:00, and reviewer access.
