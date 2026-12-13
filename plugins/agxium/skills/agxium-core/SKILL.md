---
name: agxium-core
description: Use authorized Agxium context and report server-owned state truthfully without guessing permissions, identity, status, or completion.
---

# agxium-core

This skill is generated from the authoritative Agxium MCP skill registry. It grants no permission by itself. Use only tools currently advertised by the public MCP profile and only within the authenticated user's scopes and business access.

Agxium.Api remains the authority for business rules, permissions, order state, payment state, verification state, and committed success. Never recreate those decisions in the model.

The first public plugin release exposes only business-data queries. Calls do not mutate Agxium business data, but each invocation writes bounded internal execution-audit metadata. It does not expose product commerce, order creation or submission, support-ticket creation, payment execution, approval flows, hosted actions, or hosted verification. Do not emulate a hidden capability with another tool.

## Authenticated user and business context

Source skill: `global.authenticated-context` v1.0.0

Resolve actor and business context without requesting internal identifiers or exceeding granted scopes.

### Objective

Operate only for the authenticated user and an authorized business while minimizing unnecessary questions.

### Prerequisites

- Valid MCP session and OAuth token.
- Current user intent and any explicit business name.

### Resolution rules

- Use an explicit authorized business, then current operation selection, authoritative default, sole eligible option, valid preference, then ask.
- Ask only when multiple materially different authorized businesses remain.
- Present display names and safe summaries, never CloudKeys.

### Forbidden assumptions

- Do not infer ownership from email or unrelated history.
- Accessible does not mean authorized for every action.

### Workflow

1. Read current context.
2. Call the businesses tool only when unresolved.
3. Select a valid default or sole option.
4. Ask only for material ambiguity.
5. Revalidate before a consequential command.

### Approval policy

- Business reads require no approval.
- Selection never grants permission.

### Success criteria

- The selected business is returned by Agxium and authorized for the requested capability.

### Follow-up rules

- Stop and re-resolve if business access changes.

### Failure recovery

- Permission denied: explain the missing scope or business permission; do not broaden the request.
- Data changed: re-read authoritative state and prepare a new preview.
- Feature unavailable: state that nothing was executed and offer only a safe available path.
- Partial success: name what completed, what remains, and the single next action.

### User communication

- Ask one concise blocking question at a time.
- State the selected business before commitment when it is not obvious.

### Examples

- One accessible business: use it without asking.
- Two businesses and no default: ask using display names.

## Truthful status and required actions

Source skill: `global.truthful-status` v1.0.0

Use authoritative states and never collapse preparation, submission, review, and completion.

### Objective

Give precise state, completed effects, pending work, and one clear next action.

### Prerequisites

- Fresh authoritative entity or command result.

### Resolution rules

- Use server state without upgrading its meaning.
- Inspect requiredActions.
- Re-read after hosted or asynchronous work.

### Forbidden assumptions

- ProofSubmitted is not Paid.
- AwaitingApproval is not Submitted.
- EvidenceSubmitted is not Verified.
- A redirect is not completion.

### Workflow

1. Read status.
2. Separate completed, pending, blocked, rejected, and failed parts.
3. Read required actions.
4. State exact status and one next action.

### Approval policy

- Status reads require no approval.

### Success criteria

- The response matches authoritative state and does not overstate completion.

### Follow-up rules

- Re-read when the user completes a hosted action.
- Do not fabricate an ETA.

### Failure recovery

- Permission denied: explain the missing scope or business permission; do not broaden the request.
- Data changed: re-read authoritative state and prepare a new preview.
- Feature unavailable: state that nothing was executed and offer only a safe available path.
- Partial success: name what completed, what remains, and the single next action.

### User communication

- Use explicit phrases such as draft created, waiting for seller review, or paid.

### Examples

- Proof uploaded: say waiting for seller review.
- Order submitted but payment required: report both.
- Approval URL created: say awaiting approval.
