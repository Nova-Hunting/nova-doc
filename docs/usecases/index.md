---
icon: material/briefcase-search
title: Monitoring and hunting
---

# Monitoring and hunting with NOVA

NOVA finds prompts that match your rules. Where you run it depends on where your prompts are.

![Where NOVA fits in an AI system](nova_architecture.png)

## Three ways to use it

| Approach | How it works | Best when |
|---|---|---|
| **Hunt in exported logs** | Export prompts from a service and scan the file with `novarun -f` | You use a hosted service such as ChatGPT or Claude |
| **Scan your own logs** | Log prompts in your application, then scan them on a schedule | You call model APIs from your own code |
| **Check prompts live** | Call the [Python SDK](../SDK.md) before a prompt reaches the model | You want to block, flag or redact in real time |

## Hunt in exported logs

The quickest way to start. You need prompts in a text file, one per line, and a rule file.

```bash
git clone https://github.com/Nova-Hunting/nova-rules
novarun -r nova-rules/jailbreak.nov -f prompts.txt
```

Guides for specific sources:

- [ChatGPT exports](openai.md)
- [Claude exports](anthropic.md)
- [Ollama history](ollama.md)

## Scan your own logs

If your application sends prompts to a model API, record each prompt before you send it. Then scan the log the same way, on a schedule or in a pipeline.

`novarun` returns exit code `0` when at least one prompt matched and `1` when none did, so a scheduled job can alert on matches. See [Exit codes](../quickstarts/running.md#exit-codes).

## Check prompts live

Put NOVA in the request path with the SDK:

```python
from nova.sdk import Nova

nova = Nova(rules_path="nova-rules/")

def handle(prompt: str) -> str:
    result = nova.scan(prompt)
    if not result.allowed:
        return "This request was blocked."
    return call_your_model(result.sanitized_text)
```

Keyword and semantic rules add little delay. Rules with LLM checks add a model call, so put cheap patterns in front of them. See [Speed](../SDK.md#speed).

## Next

- [What to detect](overview.md): ideas for rules.
- [Rule cookbook](../rules/cookbook.md): rules to copy.
