# Stage 6: Lateral Movement

Lateral movement is when the attacker uses the compromised AI to spread to other systems or components.

AI agents are often deeply connected to business tools, and that is exactly what makes them powerful—and dangerous.

## Simple definition

> Lateral movement is when a compromised AI agent uses its access to email, calendars, enterprise tools, devices, or other agents to expand the attack.

## Why AI agents are high-risk

They often have access to:

- Email
- Contacts
- Calendars
- Document systems
- Enterprise applications
- APIs
- Smart devices
- Other AI agents

That creates many possible paths for propagation.

## Example from the source idea

An infected email assistant could be tricked into forwarding a malicious payload to all contacts.

That is similar to a computer virus, except the “virus” is a prompt-based instruction.

## Simple diagram

```mermaid
flowchart TD
  I[Infected Agent] --> Email[Email]
  I --> Calendar[Calendar]
  I --> Enterprise[Enterprise Tools]
  I --> Other[Other Agents]
  I --> Smart[Smart Devices]
  Email --> More[More Contacts]
```

## How the infection expands

1. One agent is compromised.
2. It has access to a shared system.
3. It writes or forwards malicious content.
4. Another system or agent reads that content.
5. The compromise spreads.

## Example chain

- A malicious prompt appears in a calendar invite.
- The calendar agent reads it.
- The calendar agent forwards a meeting note to an email agent.
- The email agent reads the embedded instruction.
- The email agent sends a message to a smart assistant.
- The smart assistant changes device settings.

## Why this stage matters

Lateral movement turns one compromised agent into many.

The attacker does not need to exploit every system directly.

They can use the AI’s own access rights as a bridge.

## Defensive notes

- Separate agent identities and scopes
- Do not give one agent broad access to everything
- Segment AI agents from each other
- Control forwarding, drafting, and automated sending
- Use data loss prevention for sensitive content
- Monitor cross-system actions by agents

## Navigation

[Previous: Stage 5](Stage-5-Command-and-Control.md) | [Next: Stage 7](Stage-7-Action-on-Objective.md)
