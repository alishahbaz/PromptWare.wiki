# Stage 7: Action on Objective

The final stage is **action on objective**.

This is the end game.

This is the point where the attacker finally causes the real harm they originally wanted.

## Simple definition

> Action on objective is when the compromised AI system carries out the attacker’s final harmful goal.

## Common objectives

### 1. Data theft

The attacker steals:

- Customer data
- Employee data
- Credentials
- Business secrets
- Private documents

### 2. Financial fraud

The attacker may try to:

- Initiate payments
- Approve transfers
- Manipulate invoices
- Move cryptocurrency
- Create fraudulent transactions

### 3. Arbitrary code execution

If the AI has coding or system access, the attacker may be able to:

- Generate malicious scripts
- Modify code
- Trigger system actions
- Propagate malware through the environment

## Simple diagram

```mermaid
flowchart LR
  A[Compromised AI] --> B[Data theft]
  A --> C[Financial fraud]
  A --> D[Code execution]
  A --> E[Business disruption]
```

## Why this stage is the most important

Everything before this stage is setup.

The final action is where the attack becomes real.

At this point, PromptWare behaves just like regular malware.

The difference is that it is executed through **reasoning**, not only through executable code.

## Example

A compromised business assistant is manipulated to:

1. Locate a sensitive export file
2. Compress it
3. Send it to an external address
4. Mark the task as complete

That is a completed attack.

## Defensive notes

- Require approval for high-impact actions
- Monitor exports, payments, and code changes
- Use canary tokens for sensitive data
- Sandbox code generation and execution
- Alert on unusual sequences of actions
- Log every tool call and external action

## Navigation

[Previous: Stage 6](Stage-6-Lateral-Movement.md) | [Next: Defense Strategy](Defense-Strategy.md)
