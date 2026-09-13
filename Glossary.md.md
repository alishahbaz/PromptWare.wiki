# Glossary

## PromptWare

A new malware execution model in which attackers use malicious prompts to manipulate generative AI chatbots or AI agents.

## Prompt injection

The act of inserting a prompt that changes how an AI system behaves.

There are two main forms:

- **Direct prompt injection**: the attacker talks directly to the AI
- **Indirect prompt injection**: malicious instructions are hidden in content the AI later reads

## Kill chain

A step-by-step model that describes the stages of an attack, from initial access to the attacker’s final objective.

## Jailbreak

A technique used to make an AI model ignore or weaken its safety rules.

## Privilege escalation

In this context, gaining greater control over the AI’s reasoning and actions, even if no traditional system administrator account is involved.

## LLM

Large language model. The AI system that processes text and generates responses.

## Token

A unit of text processed by an LLM.

In prompt-based attacks, everything—data and instructions—can end up being treated as tokens.

## Agent

An AI system that can take actions, not just answer questions.

An agent may use tools, call APIs, read memory, or interact with other systems.

## RAG

Retrieval-augmented generation.

A technique where an AI system retrieves external documents or data and uses that retrieved content when responding.

## Persistence

A technique that allows an attacker to maintain access or influence over time.

In PromptWare, this often means placing malicious prompts in long-term memory or referenced data.

## C2

Command and control.

A channel or method used by an attacker to remotely direct a compromised system.

In PromptWare, the AI’s own internet access can become the C2 channel.

## Lateral movement

Spreading from one compromised system or component to another.

In AI environments, this can happen through email, calendars, shared tools, other agents, or connected devices.

## Action on objective

The final stage of an attack where the attacker achieves the actual goal, such as data theft, fraud, or code execution.

## Zero trust

A security model that assumes no user, system, or service should be automatically trusted.

For PromptWare, this means assuming the AI may already be compromised.

## AI gateway

A layer in front of an AI system used to inspect, filter, and control prompts and responses.

## Untrusted execution environment

A system that should be treated as potentially compromised rather than trusted by default.

In PromptWare defense, AI agents should often be treated this way.

## Navigation

[Back to Defense Strategy](Defense-Strategy.md) | [Home](Home.md)
