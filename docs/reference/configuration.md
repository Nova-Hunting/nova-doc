---
icon: material/tune
title: Configuration
---

# Configuration

NOVA works with no configuration for keyword rules. You configure it to connect an LLM provider or to turn on typed questions.

Settings can come from three places. When the same setting is given more than once, the first of these wins:

1. An explicit option: a command-line flag or an argument in Python.
2. An environment variable.
3. A configuration file.

## Environment variables

### API keys

| Variable | Provider |
|---|---|
| `OPENAI_API_KEY` | OpenAI |
| `ANTHROPIC_API_KEY` | Anthropic |
| `OPENROUTER_API_KEY` | OpenRouter, for LLM checks and typed questions |
| `GROQ_API_KEY` | Groq |
| `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT` | Azure OpenAI |
| `OLLAMA_HOST` | Ollama server address. Default `http://localhost:11434` |

### Models

| Variable | Sets the model for |
|---|---|
| `OPENAI_LLM_MODEL` | OpenAI |
| `ANTHROPIC_LLM_MODEL` | Anthropic |
| `OPENROUTER_LLM_MODEL` | OpenRouter |
| `GROQ_LLM_MODEL` | Groq |
| `AZURE_OPENAI_LLM_MODEL` or `AZURE_OPENAI_DEPLOYMENT` | Azure OpenAI deployment |
| `OLLAMA_LLM_MODEL` | Ollama |
| `NOVA_LLM_MODEL` | Any provider, when its own variable is not set |

### OpenRouter attribution

| Variable | Sent as |
|---|---|
| `OPENROUTER_HTTP_REFERER` | `HTTP-Referer` header |
| `OPENROUTER_APP_TITLE` | `X-OpenRouter-Title` header |

## Typed questions

These settings control [typed questions](../rules/typed-questions.md). Each can be set as a `decision_config` key in Python, as an environment variable, or in the `[decision]` section of a configuration file.

| Setting | Environment variable | Default | Allowed |
|---|---|---|---|
| `enabled` | `NOVA_DECISION_ENABLED` | `false` | `true` or `false` |
| `provider` | `NOVA_DECISION_PROVIDER` | `openrouter` | `openrouter` or `ollama` |
| `model` | `NOVA_DECISION_MODEL` | `typesafe/jev-1.14` | Any model the provider serves. Required for Ollama |
| `host` | `NOVA_DECISION_HOST` | `OLLAMA_HOST`, then `http://localhost:11434` | Ollama server address |
| `timeout_seconds` | `NOVA_DECISION_TIMEOUT_SECONDS` | `15` | Up to 120 |
| `connect_timeout_seconds` | `NOVA_DECISION_CONNECT_TIMEOUT_SECONDS` | `3` | Up to 120 |
| `retries` | `NOVA_DECISION_RETRIES` | `1` | 0 to 2 |
| `max_concurrency` | `NOVA_DECISION_MAX_CONCURRENCY` | `4` | 1 to 32 |
| `max_request_bytes` | `NOVA_DECISION_MAX_REQUEST_BYTES` | `131072` | Up to 10 MB |
| `max_response_bytes` | `NOVA_DECISION_MAX_RESPONSE_BYTES` | `1048576` | Up to 10 MB |

On the command line, `--decision`, `--skip-decision`, `--decision-provider`, `--decision-model` and `--decision-host` set the first four.

```python
from nova.sdk import Nova

nova = Nova(
    rules_path="rules/",
    decision_config={"enabled": True, "timeout_seconds": 30},
)
```

An unknown setting name is an error, so a typo does not go unnoticed.

## Configuration file

The file uses INI format.

```ini
[llm]
provider = openrouter
model = openai/gpt-5.2

[api_keys]
openrouter = sk-or-...

[decision]
enabled = true
provider = openrouter
model = typesafe/jev-1.14
timeout_seconds = 15
```

| Section | Keys |
|---|---|
| `[llm]` | `provider`, `model`. Also `endpoint` for Azure and `host` for Ollama |
| `[api_keys]` | `openai`, `anthropic`, `openrouter`, `groq`, `azure_openai` |
| `[decision]` | The settings in the table above |

### Where NOVA looks for the file

| How | `[llm]` and `[api_keys]` | `[decision]` |
|---|---|---|
| `novarun -c path/to/file.ini` | Applied | Applied |
| `./nova.ini` or `~/.nova/config.ini`, found automatically | Not applied by `novarun` | Applied |

In short: pass `-c` to use a file for the LLM provider and keys. The `[decision]` section is also picked up from the two default locations.

When you pass `-c` and the file is missing or malformed, `novarun` stops with an error.

!!! warning "Keep keys out of version control"
    A configuration file with API keys is a secret. Do not commit it. Environment variables or a secret manager are safer for shared projects.

## Semantic model

Semantic patterns use the `all-MiniLM-L6-v2` sentence-transformers model. It is downloaded on first use and runs locally.
