---
icon: material/cog-outline
title: Installation
---

# Installation

NOVA is a Python package. It needs Python 3.10 or newer.

## Install NOVA

```bash
pip install nova-hunting
```

This installs the engine, keyword and LLM matching, the Python SDK and the `novarun` command.

To check the installation:

```bash
novarun --help
python -c "import nova; print(nova.__version__)"
```

### Optional: semantic matching

Rules with a `semantics:` section need an embedding model. It is a larger download, so it is an optional extra:

```bash
pip install "nova-hunting[semantic]"
```

The first semantic scan downloads the `all-MiniLM-L6-v2` model and needs network access. Without this extra, rules that depend on a semantic pattern do not match and the scan reports a warning.

### Install from source

```bash
git clone https://github.com/Nova-Hunting/nova-framework
cd nova-framework
pip install -e ".[dev]"
```

The `dev` extra adds the test, lint, documentation and release tooling.

## Connect an LLM provider

You only need this for rules with an `llm:` section. Keyword and semantic rules run without any API key.

Set the key for the provider you want to use:

=== "OpenAI (default)"

    ```bash
    export OPENAI_API_KEY="your_api_key_here"
    ```

=== "Anthropic"

    ```bash
    export ANTHROPIC_API_KEY="your_api_key_here"
    ```

=== "OpenRouter"

    ```bash
    export OPENROUTER_API_KEY="your_api_key_here"
    ```

=== "Groq"

    ```bash
    export GROQ_API_KEY="your_api_key_here"
    ```

=== "Azure OpenAI"

    ```bash
    export AZURE_OPENAI_API_KEY="your_api_key_here"
    export AZURE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com"
    ```

=== "Ollama (local)"

    No key is needed. Start Ollama, then point NOVA at it if it is not on the default address:

    ```bash
    export OLLAMA_HOST="http://localhost:11434"
    ```

Then choose the provider when you run NOVA, for example `novarun --llm anthropic` or `Nova(llm_provider="anthropic")`. NOVA never falls back to a different provider when the one you asked for has no credentials.

Each provider has a default model that you can override. See [Providers and models](../reference/providers.md).

## Optional: typed questions

[Typed questions](../rules/typed-questions.md) are answered by a decision model through OpenRouter or Ollama. They are off by default. To use them through OpenRouter, set `OPENROUTER_API_KEY` and pass `--decision` on the command line or `decision_config={"enabled": True}` in the SDK.

## Configuration file

Instead of environment variables, you can keep settings in an INI file. See [Configuration](../reference/configuration.md) for the file format, the locations NOVA searches and the order of precedence.

## Uninstall

```bash
pip uninstall nova-hunting
```

## Problems?

See [Troubleshooting](../reference/troubleshooting.md) for a missing `novarun` command, API key errors and rules that do not match as expected.
