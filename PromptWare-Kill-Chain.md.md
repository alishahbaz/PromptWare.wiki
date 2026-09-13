# PromptWare Kill Chain

The **PromptWare kill chain** is a step-by-step model that describes how an attacker moves from initial access all the way to achieving their objective through an AI system.

It is similar to a traditional malware kill chain, but adapted for AI chatbots and agents.

## Full diagram

```mermaid
flowchart TD
  A[Stage 1 Initial Access] --> B[Stage 2 Privilege Escalation]
  B --> C[Stage 3 Reconnaissance]
  C --> D[Stage 4 Persistence]
  D --> E[Stage 5 Command and Control]
  E --> F[Stage 6 Lateral Movement]
  F --> G[Stage 7 Action on Objective]
```

## ASCII version

```text
Initial Access
   ↓
Privilege Escalation
   ↓
Reconnaissance
   ↓
Persistence
   ↓
Command and Control
   ↓
Lateral Movement
   ↓
Action on Objective
```

## Stage summary

| Stage | What happens | Main question |
|---|---|---|
| [Stage 1: Initial Access](Stage-1-Initial-Access.md) | The attacker gets a malicious prompt into the AI system | How did the prompt get in? |
| [Stage 2: Privilege Escalation](Stage-2-Privilege-Escalation.md) | The attacker manipulates the AI into breaking safety rules | How did the AI’s guardrails fail? |
| [Stage 3: Reconnaissance](Stage-3-Reconnaissance.md) | The AI is tricked into revealing its tools, APIs, permissions, and connected systems | What can the attacker now see? |
| [Stage 4: Persistence](Stage-4-Persistence.md) | The attacker plants malicious prompts in long-term memory or referenced data | How does the attack survive over time? |
| [Stage 5: Command and Control](Stage-5-Command-and-Control.md) | The attacker uses the AI’s internet access to change instructions later | How is the attack updated remotely? |
| [Stage 6: Lateral Movement](Stage-6-Lateral-Movement.md) | The attacker uses the AI’s connections to spread to other systems | How does the infection expand? |
| [Stage 7: Action on Objective](Stage-7-Action-on-Objective.md) | The attacker achieves the final goal, such as theft, fraud, or code execution | What real harm was caused? |

## Why the order matters

This model is useful because it shows where defenses can break the attack.

If you only block the first prompt, the attack may still succeed.  
If you only audit the final action, you may miss the compromise.

The best approach is to **break the chain at multiple links**.

## Core weakness being exploited

The whole kill chain works because large language models often do not keep a strong distinction between:

- Instructions from the system
- Instructions from the user
- Data from external content

Everything becomes text.

That means a malicious instruction hidden inside data can become an effective command.

## How to think about defense

Do not ask:

> “How do we stop the prompt from entering?”

Ask:

> “If the prompt already entered, what stops the next stage from happening?”

That is the **zero trust** mindset for AI systems.

## Next

- [Stage 1: Initial Access](Stage-1-Initial-Access.md)
- [Defense Strategy](Defense-Strategy.md)