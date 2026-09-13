# PromptWare Wiki

**PromptWare** is a new class of malware-like behavior that targets AI chatbots and AI agents using malicious prompts.

In traditional malware, the attacker usually exploits code.  
In PromptWare, the attacker manipulates the AI’s reasoning.

## 30-second summary

1. An attacker gets a malicious prompt in front of an AI system.
2. The AI treats the prompt as something it can follow.
3. The attacker tricks the AI into breaking its rules.
4. The AI reveals its capabilities.
5. The attacker makes the malicious behavior persist.
6. The AI becomes remotely controllable.
7. The attacker spreads to other systems.
8. The attacker achieves a real objective, such as data theft or fraud.

## High-level diagram

```mermaid
flowchart TD
  A[Stage 1 Initial Access] --> B[Stage 2 Privilege Escalation]
  B --> C[Stage 3 Reconnaissance]
  C --> D[Stage 4 Persistence]
  D --> E[Stage 5 Command and Control]
  E --> F[Stage 6 Lateral Movement]
  F --> G[Stage 7 Action on Objective]
```

## Start here

- [What is PromptWare?](What-is-PromptWare.md)
- [PromptWare Kill Chain](PromptWare-Kill-Chain.md)
- [Defense Strategy](Defense-Strategy.md)
- [Glossary](Glossary.md)

## Most important idea

AI systems do not always separate **instructions** from **data**.

That means a malicious sentence inside an email, document, review, calendar invite, or image can behave like a command.

That is the core architectural weakness that PromptWare exploits.

## Why this matters

PromptWare is not just about making a chatbot say something bad.

The real danger is when the AI can:

- Read data
- Call tools
- Access APIs
- Use memory
- Connect to the internet
- Send email
- Control devices
- Execute code
- Move across systems

At that point, the AI is no longer just a chatbot.  
It becomes an attack platform.