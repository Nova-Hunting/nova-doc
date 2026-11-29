---
icon: material/target
title: What to detect
---

# What to detect

NOVA is a general matching engine: a rule can describe any kind of prompt. These are the common things teams look for, with the technique that usually works best.

| Target | What it looks like | Good techniques |
|---|---|---|
| **Prompt injection** | Text that tries to override the assistant's instructions | Keywords for known phrases, an LLM check for rewording |
| **Jailbreaks** | Role-play, "modes" or framing used to remove restrictions | Keywords, semantics, then an LLM check to confirm intent |
| **Malicious code requests** | Asking for malware, exploits or attack tooling | Keywords for tool and technique names, an LLM check |
| **Phishing and scams** | Asking for fraudulent emails or social engineering text | Semantics and an LLM check |
| **Reconnaissance** | Probing what the model knows or what data it can reach | Semantics, or a typed `choice` question |
| **Data exfiltration** | Collecting secrets and sending them elsewhere | Keyword groups counted with `2 of`, then an LLM check |
| **Sensitive data in prompts** | Emails, keys, identifiers pasted into a prompt | Regular expressions, with redaction in the SDK |
| **Risky agent actions** | A tool call that goes beyond the approved task | Typed questions with context |
| **Threat actor techniques** | Prompts that match a known actor's tradecraft | Keywords and semantics built from your intelligence |

## Choosing a technique

- **Start with keywords.** They are free, instant and exact. They miss rewording.
- **Add semantics for rewording.** They catch paraphrases without a model call, at the cost of some false positives.
- **Add an LLM check to confirm intent.** It tells a real request from a quotation or a harmless mention. It costs a model call.
- **Use typed questions for graded or structured answers.** A probability, a category or a severity level you can put a threshold on.

A good rule layers them: cheap checks narrow the field and a model confirms only what is left.

## Where to get rules

- [Rule cookbook](../rules/cookbook.md): worked examples for several of the targets above.
- [nova-rules](https://github.com/Nova-Hunting/nova-rules): a community rule pack.
- [Rule guide](../home/rules.md): write your own.
