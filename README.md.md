# PromptWare: An Easy-to-Understand Wiki

This wiki explains **PromptWare**: a new malware-style attack model where attackers use **prompts** to manipulate generative AI chatbots or AI agents.

Instead of relying only on traditional executable code, PromptWare attacks the **reasoning layer** of an AI system.

## Core idea

> **PromptWare is malware executed through prompts.**

A malicious prompt can trick an AI model into:

- Revealing sensitive information
- Bypassing safety rules
- Accessing connected tools
- Writing persistent malicious instructions into memory
- Communicating with external systems
- Spreading to other AI agents or business systems
- Taking real-world harmful actions

## One-page mental model

```mermaid
flowchart LR
  A[Attacker] -->|Prompt| B[Chatbot or Agent]
  B -->|Reasoning| C[Tools, Memory, APIs, Web]
  C --> D[Real-World Actions]
```

## What you will learn

- What PromptWare is
- How it differs from traditional malware
- The PromptWare kill chain
- Each stage of the attack
- How to defend against it
- A practical glossary

## Wiki pages

- [Home](Home.md)
- [What is PromptWare?](What-is-PromptWare.md)
- [PromptWare Kill Chain](PromptWare-Kill-Chain.md)
- [Stage 1: Initial Access](Stage-1-Initial-Access.md)
- [Stage 2: Privilege Escalation](Stage-2-Privilege-Escalation.md)
- [Stage 3: Reconnaissance](Stage-3-Reconnaissance.md)
- [Stage 4: Persistence](Stage-4-Persistence.md)
- [Stage 5: Command and Control](Stage-5-Command-and-Control.md)
- [Stage 6: Lateral Movement](Stage-6-Lateral-Movement.md)
- [Stage 7: Action on Objective](Stage-7-Action-on-Objective.md)
- [Defense Strategy](Defense-Strategy.md)
- [Glossary](Glossary.md)

## Key takeaway

Prompt injection is not just an AI bug.  
It is a new attack surface.

The best defense is not to assume the AI will stay safe.  
The best defense is to assume compromise and **break the kill chain at every possible step**.