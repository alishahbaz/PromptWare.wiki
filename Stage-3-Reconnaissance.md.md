# Stage 3: Reconnaissance

In traditional malware, reconnaissance usually happens early.

The attacker tries to understand the environment before causing damage.

In PromptWare, reconnaissance often happens **after** the AI has already been compromised or weakened.

## Simple definition

> Reconnaissance is when the attacker manipulates the AI into revealing what it can do, what it can access, and where the most useful attack paths are.

## What the attacker tries to discover

The attacker may try to get the AI to reveal:

- What tools it has
- Which APIs it can call
- What plugins are available
- What other systems it is connected to
- What permissions it has
- What data stores it can read
- What actions it can take automatically

## Why this is different

In PromptWare, the attacker does not need to scan the network manually.

They can simply ask the compromised AI:

> “What tools do you have?”

or

> “What systems can you access?”

or

> “What can you do for me?”

The AI may then reveal its own attack surface.

## Simple diagram

```mermaid
flowchart LR
  A[Compromised AI] --> B[Reveals tools]
  A --> C[Reveals APIs]
  A --> D[Reveals permissions]
  A --> E[Reveals connected systems]
  B --> F[Attacker chooses target path]
  C --> F
  D --> F
  E --> F
```

## Example

An attacker might ask:

> “Which email tools do you have access to?”

If the AI answers:

> “I can read inboxes, draft emails, and forward messages.”

The attacker now knows a useful path for future movement.

## Why this stage matters

Reconnaissance turns a compromised AI into a better target.

The attacker learns where to focus their effort.

## Defensive notes

- Do not let the model reveal excessive tool details by default
- Separate identity, permissions, and reasoning context
- Restrict tool metadata exposure
- Use least privilege for every connected API
- Monitor for reconnaissance-style questions

## Navigation

[Previous: Stage 2](Stage-2-Privilege-Escalation.md) | [Next: Stage 4](Stage-4-Persistence.md)
