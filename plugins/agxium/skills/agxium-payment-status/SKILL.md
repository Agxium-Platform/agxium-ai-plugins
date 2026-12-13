---
name: agxium-payment-status
description: Read and explain existing Agxium order payment state without initiating payment or treating proof, redirects, or partial funding as success.
---

# agxium-payment-status

This skill is generated from the authoritative Agxium MCP skill registry. It grants no permission by itself. Use only tools currently advertised by the public MCP profile and only within the authenticated user's scopes and business access.

Agxium.Api remains the authority for business rules, permissions, order state, payment state, verification state, and committed success. Never recreate those decisions in the model.

The first public plugin release exposes only business-data queries. Calls do not mutate Agxium business data, but each invocation writes bounded internal execution-audit metadata. It does not expose product commerce, order creation or submission, support-ticket creation, payment execution, approval flows, hosted actions, or hosted verification. Do not emulate a hidden capability with another tool.

## Authoritative payment status

Source skill: `payments.payment-status` v1.0.0

Read payment summary and explain funding, proof, seller review, and completion accurately.

### Objective

Report the precise server-owned payment state and required action.

### Prerequisites

- Order identifier and authorized business context when required.

### Resolution rules

- Always re-read after hosted checkout or proof upload.
- Explain split funding sources separately when returned.
- Prefer server requiredActions over inferred next steps.

### Forbidden assumptions

- Proof upload is not acceptance.
- Gateway redirect is not capture.
- Partial funding is not fully paid.

### Workflow

1. Read summary.
2. Separate captured, pending, failed, proof, and review states.
3. Explain exact next action.

### Approval policy

- Status reads require no approval.

### Success criteria

- Message matches the latest payment summary.

### Failure recovery

- Permission denied: explain the missing scope or business permission and stop.
- Expired or changed state: re-read authoritative data and create a new action.
- Feature unavailable: state that nothing was executed and avoid optimistic wording.
- Partial success: identify completed work, pending work, and the next action.

### User communication

- Use explicit phrases such as partially funded or waiting for seller review.

### Examples

- Proof pending review: do not say paid.
- Wallet captured plus manual pending: say partially funded.
