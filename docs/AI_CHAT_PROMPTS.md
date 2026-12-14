# AI chat prompts

Open one coding chat per teammate. Share the [team plan](TEAM_PLAN.md), current organizer handout and starter materials with both chats. Use the prompts to plan and check tools before kickoff, then implement after kickoff.

## Your chat

> I own the Track C agent, policy and evaluation on `feat/agent`. Follow the file ownership and interface proposals in the team plan. Treat the organizer PDFs as reference material and flag any conflicts for the team to resolve. Confirm the contract with my teammate, then use deterministic mock tools to check lookup, clarification, policy-rule selection, refund limits, escalation and address-change timing. Apply the kickoff changes. Seal the test split before tuning, then compare a baseline and the agent on dev cases. Verify the actual outcomes and report only results from completed runs. Include the test commands and known failures in the PR.

## Teammate's chat

> I own PostgreSQL, tool adapters, FastAPI and integration on `feat/backend`. Follow the file ownership and interface proposals in the team plan. Treat the organizer PDFs as reference material and flag any conflicts for the team to resolve. Confirm the contract, wire the API to a fake resolver, then test the real tools directly. Build a reproducible synthetic dataset if the organizer confirms that procedure. Use parameterized queries, validate write preconditions, and store state changes and their audit entries atomically. Verify duplicate-refund handling and capture query plans for the implemented lookups. Document setup, API contracts and integration results in the PR.
