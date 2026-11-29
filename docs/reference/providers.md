---
icon: material/cloud-outline
title: Providers and models
---

# Providers and models

NOVA calls a model for two things, and each has its own provider setting:

| Used for | Selected with | Providers |
|---|---|---|
| Quoted LLM checks: `$x = "question" (0.7)` | `--llm` or `llm_provider` | OpenAI, Anthropic, Azure OpenAI, OpenRouter, Groq, Ollama |
| [Typed questions](../rules/typed-questions.md): `noul`, `choice`, `score` | `--decision-provider` or `decision_config` | OpenRouter, Ollama |

Keyword and semantic patterns never call a provider.

## LLM providers

| Provider | `--llm` value | API key | Default model |
|---|---|---|---|
| OpenAI | `openai` (default) | `OPENAI_API_KEY` | `gpt-4o-mini` |
| Anthropic | `anthropic` | `ANTHROPIC_API_KEY` | `claude-opus-5-5` |
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` | `openai/gpt-5.2` |
| Groq | `groq` | `GROQ_API_KEY` | `openai/gpt-oss-120b` |
| Azure OpenAI | `azure` | `AZURE_OPENAI_API_KEY` and `AZURE_OPENAI_ENDPOINT` | deployment `gpt-35-turbo` |
| Ollama | `ollama` | none. `OLLAMA_HOST` sets the server | `llama3` |

NOVA uses exactly the provider you select. If its key is missing, it stops with an error; it does not switch to another provider.

## Choose a model

=== "Command line"

    ```bash
    novarun -r rule.nov -p "text" -l anthropic -m claude-haiku-5-5
    ```

=== "Python SDK"

    ```python
    nova = Nova(rules_path="nova-rules/", llm_provider="anthropic", llm_model="claude-haiku-5-5")
    ```

=== "Environment"

    ```bash
    export ANTHROPIC_LLM_MODEL="claude-haiku-5-5"
    ```

NOVA takes the model from the first of these that is set:

1. `-m` on the command line, or `llm_model` in the SDK.
2. The provider's variable: `OPENAI_LLM_MODEL`, `ANTHROPIC_LLM_MODEL`, `AZURE_OPENAI_LLM_MODEL`, `GROQ_LLM_MODEL`, `OLLAMA_LLM_MODEL` or `OPENROUTER_LLM_MODEL`.
3. `NOVA_LLM_MODEL`, shared by all providers.
4. The provider's default model.

!!! tip "Pick a model for the volume you scan"
    Every LLM check is one model call per prompt. For high-volume scanning, a small, fast model is usually enough for a yes/no question. Test your rules again whenever you change the model, because answers and confidence values differ between models.

## Provider notes

### OpenAI

Works with any chat model that supports JSON output. NOVA asks for a low temperature to keep answers stable. Models that only accept their default temperature are handled automatically: NOVA retries without it and logs a warning once.

### Anthropic

Set `ANTHROPIC_API_KEY`. The default model, `claude-opus-5-5`, is a large model. For high-volume scanning, set a smaller one such as `claude-haiku-5-5`.

### OpenRouter

One key gives access to models from many vendors. The model is an OpenRouter slug such as `openai/gpt-5.2` or `anthropic/claude-opus-4.7`.

Optional attribution headers:

```bash
export OPENROUTER_HTTP_REFERER="https://your-app.example"
export OPENROUTER_APP_TITLE="Your App Name"
```

See the [OpenRouter guide](../usecases/openrouter.md).

### Groq

Set `GROQ_API_KEY`. NOVA uses the Groq Python package when it is installed and plain HTTP requests otherwise.

### Azure OpenAI

Set both `AZURE_OPENAI_API_KEY` and `AZURE_OPENAI_ENDPOINT`. The "model" is your deployment name: pass it with `-m`, `llm_model` or `AZURE_OPENAI_DEPLOYMENT`.

### Ollama

Runs models on your own machine, so prompts do not leave it. Start Ollama and pull a model first:

```bash
ollama pull llama3
novarun -r rule.nov -p "text" -l ollama -m llama3
```

Set `OLLAMA_HOST` if the server is not at `http://localhost:11434`. Small local models follow the answer format less reliably than hosted ones; check your rules with `-v`.

## Decision providers

Typed questions use a decision model, not a chat model.

| Provider | Selected with | Credentials | Default model |
|---|---|---|---|
| OpenRouter Decisions | `--decision-provider openrouter` (default) | `OPENROUTER_API_KEY` | `typesafe/jev-1.14` |
| Ollama | `--decision-provider ollama` | none | none. You must name one |

Typed questions are off until you enable them. See [Typed questions](../rules/typed-questions.md#turn-typed-questions-on).

## What is sent to a provider

| Check | Sent |
|---|---|
| Keywords | Nothing |
| Semantics | Nothing. The embedding model runs locally after a one-time download |
| Quoted LLM check | Your question and the scanned text |
| Typed question | Your question, its options or levels, the scanned text and any context you pass |

API keys are read from the environment or your configuration file and are sent only to the provider they belong to.
