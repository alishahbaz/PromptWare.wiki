# Defense Strategy

Prompt injection is not going away.

So the goal is not to pretend we can stop every initial access attempt.

The goal is to **break the kill chain at multiple points**.

## Core principle

> Assume breach.

This is a zero trust approach.

Assume the attacker may already be inside the system through a prompt, document, email, memory entry, or connected tool.

Then design the system so the attack still fails.

## The main mindset shift

Do not treat AI agents as trusted assistants.

Treat them as:

- Untrusted execution environments
- Potentially compromised reasoning engines
- Hostile runtimes with access to sensitive tools

That changes how you design the system.

## Defense by breaking the kill chain

| Kill chain stage | What to do |
|---|---|
| [Initial Access](Stage-1-Initial-Access.md) | Filter, inspect, and separate external content from instructions |
| [Privilege Escalation](Stage-2-Privilege-Escalation.md) | Hard guardrails, restricted roles, jailbreak testing |
| [Reconnaissance](Stage-3-Reconnaissance.md) | Limit tool visibility, permissions, and metadata exposure |
| [Persistence](Stage-4-Persistence.md) | Protect memory stores, add provenance and review |
| [Command and Control](Stage-5-Command-and-Control.md) | Restrict web access, verify external content |
| [Lateral Movement](Stage-6-Lateral-Movement.md) | Segment agents, limit forwarding, enforce least privilege |
| [Action on Objective](Stage-7-Action-on-Objective.md) | Approval gates, monitoring, sandboxing, alerts |

## Defense architecture diagram

```mermaid
flowchart LR
  User[User or Content] --> Gateway[AI Gateway or Filter]
  Gateway --> Policy[Policy Engine]
  Policy --> LLM[LLM Agent]
  LLM --> Memory[Memory or RAG]
  LLM --> Tools[Tool Calls]
  LLM --> Web[Egress Proxy]
  Tools --> Approve[Action Approval]
  Approve --> Action[External Action]
  LLM --> Audit[Monitoring and Audit]
```

## Practical checklist

### 1. Assume initial access

Design as if a malicious prompt will get in.

### 2. Separate instructions from data

Mark external content clearly as data.

Do not let retrieved content automatically become commands.

### 3. Use an AI gateway

Detect and reject suspicious prompts before they reach the model.

### 4. Enforce least privilege

Give each agent only the tools it truly needs.

### 5. Constrain tool access

Prefer narrow, scoped APIs over broad access.

### 6. Protect memory

Treat agent memory as a potentially compromised store.

### 7. Restrict web access

Allow only trusted sources and verify content before execution.

### 8. Require approval for high-impact actions

Payments, exports, deletions, code execution, and bulk sends should need approval.

### 9. Monitor behavior patterns

Watch for:

- Recon-style questions
- Sudden changes in behavior
- Repeated external fetches
- Bulk forwarding
- Access to sensitive stores
- Tool calls that do not match normal patterns

### 10. Test continuously

Use red teaming, prompt injection testing, and regular alignment testing.

## What not to do

- Do not assume the model is safe by default.
- Do not give one agent access to everything.
- Do not trust external content just because it arrived through a normal channel.
- Do not allow unreviewed memory writes.
- Do not allow autonomous high-impact actions without controls.

## Final takeaway

PromptWare forces us to rethink security from the ground up.

This is not a simple bug that vendors will patch away quickly.

It is a new class of malware.

Because we cannot fully eliminate initial access, we must **break the chain**.
