---
icon: material/pyramid
title: Why NOVA
---

# Why I created NOVA

Generative AI is being deployed everywhere: in chatbots, in automation and in systems that handle sensitive data. Each deployment adds a new way in for an attacker, and that way in is text.

## The problem: prompts are an attack surface

Language models do not fail like traditional software. Their weaknesses are exploited with words:

- **Jailbreaks** get around safety rules to produce harmful content.
- **Prompt injections** make a model follow instructions it was never meant to follow.
- **Data leakage** exposes private or proprietary information.
- **Adversarial prompts** trick a model into misleading or malicious output.

Most security teams still review prompts by hand or with a few regular expressions. Traditional security tools were not built for threats written in natural language.

## The gap: guardrails are not hunting

Tools that stop a model from producing harmful content, often called guardrails, already exist. They answer the question "should this request go through?".

They do not answer a different question that defenders ask every day: "who is doing this, how often, and what does it look like?". That is hunting, and until NOVA there was no dedicated tool for hunting prompts.

## Why rules, and why they look like YARA

YARA became the standard for malware hunting because its rules are simple to read, easy to share and precise. I wanted the same for prompts.

YARA itself is not enough, because prompts are not files:

- **Wording changes.** Attackers rephrase and obfuscate. Exact patterns alone miss them.
- **Context matters.** The same words can be an attack in one prompt and a question in another.
- **Signatures alone fall short.** Subtle manipulation needs a check that understands meaning.

So NOVA keeps YARA's readable rule structure and adds what prompts require:

| Technique | What it adds |
|---|---|
| **Keywords** | Exact text and regular expressions, as in YARA |
| **Semantics** | Matching by meaning, so rewording is caught |
| **LLM checks** | A model's judgement, to tell a real attack from a mention of one |

You combine them in one condition, and you can read the rule and understand why it matched.

## What you can do with it

- Hunt for malicious prompts in the logs of your AI systems.
- Track the techniques that threat actors use against models.
- Share detections with other teams as plain text rules.
- Block, flag or redact prompts in a running application with the [Python SDK](../SDK.md).

Attackers use AI to improve their tradecraft. Defenders need tools built for that reality. NOVA is my contribution: a structured, shareable way to detect prompt-based threats.

Ready to try it? Start with the [Quickstart](../quickstarts/index.md).
