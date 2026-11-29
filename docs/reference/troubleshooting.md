---
icon: material/lifebuoy
title: Troubleshooting
---

# Troubleshooting

Find the symptom, then the fix. When a rule does not behave as expected, start by running it with `-v`:

```bash
novarun -r my_rule.nov -p "prompt to test" -v
```

## Installation

### `novarun: command not found`

Your Python scripts folder is not on `PATH`. Either run the module directly:

```bash
python -m nova.novarun -r my_rule.nov -p "text"
```

or install into a virtual environment, which puts `novarun` on the path while it is active:

```bash
python -m venv nova-env
source nova-env/bin/activate    # Windows: nova-env\Scripts\activate
pip install nova-hunting
```

### Dependency conflicts during install

Install NOVA in its own virtual environment, as shown above.

## A rule does not match

### It has a `semantics:` section

Semantic patterns need the optional extra. Without it, a rule that depends on a semantic pattern does not match and the output has a warning.

```bash
pip install "nova-hunting[semantic]"
```

The first semantic scan downloads the embedding model and needs network access.

### The model said yes, but the rule did not match

Look at the confidence line in the `-v` output:

```text
LLM Confidence Scores:
  $check: yes at 0.5500 (a yes needs 0.7)
```

The model answered yes with less confidence than the rule requires. Lower the number in the rule, for example from `(0.7)` to `(0.5)`. `(0.0)` accepts any yes.

### The warning says `answered yes without a usable confidence`

The model returned a yes but no confidence value, so NOVA cannot compare it with the threshold. This happens mostly with small local models. Use a model that follows the answer format, or set the threshold to `(0.0)` if any yes should match.

### The warning says `failed closed`

A check the rule depends on could not run: the provider returned an error, the request timed out or the answer was not valid. The rest of the message gives the reason. NOVA never counts a failed check as a match.

### It needs both a semantic pattern and an LLM check

This was a bug in NOVA 0.4.0 and earlier, fixed in 0.4.1. Upgrade with `pip install --upgrade nova-hunting`.

In the affected versions, a condition that requires a semantic pattern **and** an LLM check together does not evaluate either of them, so the rule cannot match that way:

```yara
condition:
    semantics.$override and llm.$jailbreak
```

`novarun -v` shows empty semantic and LLM sections for such a rule. The same applies to `(keywords.* or semantics.*) and llm.$check` when no keyword matched.

If you cannot upgrade yet, conditions where the two are alternatives work in every version:

```yara
condition:
    keywords.$gate and (semantics.$override or llm.$jailbreak)
```

Rules with [typed questions](../rules/typed-questions.md) are not affected.

### A keyword matches text you did not expect

Plain strings match inside longer words: `"hack"` matches `hackathon`. Use a regular expression with word boundaries:

```yara
keywords:
    $hack = /\bhack\b/i
```

### A regular expression misses different capitalisation

A regular expression without the `i` flag is case-sensitive. Write `/pattern/i`.

## LLM providers

### `OPENAI_API_KEY not set in environment variables`

The selected provider has no API key. Set the key for the provider you are using, or choose another provider with `--llm`. NOVA does not switch providers on its own. See [Providers and models](providers.md).

### `API error: 400` that mentions `temperature`

Upgrade to 0.4.0 or later. Earlier versions sent a temperature that some models reject. NOVA now retries without it.

### `API error: 404` or `model not found`

The model name is wrong or the model has been retired. Pass a current model with `-m` or `llm_model`. If you rely on the default model, upgrading NOVA updates it.

### Could not connect to Ollama

Start the Ollama service and check the address. Set `OLLAMA_HOST` if it is not `http://localhost:11434`.

### Results change between runs

Model answers vary, especially for borderline prompts and at thresholds close to the model's usual confidence. Put a keyword or semantic pattern in front of the LLM check, tighten the question, or move the threshold away from the borderline.

## Typed questions

### `INCOMPLETE` with `Reason: disabled`

Typed questions are off. Pass `--decision`, or set `decision_config={"enabled": True}` in Python.

### `INCOMPLETE` with `Reason: insufficient confidence`

The model answered below the question's `min_confidence`. This is the question working as designed: the answer is treated as unknown. Lower `min_confidence` if you want less certain answers to count.

### `INCOMPLETE` with `Reason: missing api key` or `authentication`

Set `OPENROUTER_API_KEY`, or switch to Ollama with `--decision-provider ollama --decision-model MODEL`.

### `Ollama requires an explicit Decision model`

There is no default decision model for Ollama. Name one with `--decision-model` or `model` in `decision_config`.

### `NovaEvaluationError` in Python

A typed question was asked and could not be answered. `error.causes` lists the reasons and `error.result` holds what was found before the failure. Treat it as "not checked", not as "safe".

## Loading rules

### `The 'sys1:' section was removed`

Sections named `decision`, `sys1`, `jev` and `detection` are no longer accepted. Move their declarations into the `llm:` section and change condition references to `llm.$name`. See [Upgrading to 0.4](upgrading.md).

### `Duplicate rule name loaded`

Two of the rules you are loading have the same name. Rename one, or load with `ignore_invalid_rules=True` to keep the first and skip the second.

### `Unclosed string`

A quote is missing its closing quote. The message gives the line and column.

### `must have a condition section`

Every rule needs a `condition:` section.

### `missing_scan_text` from a protected function

The argument that `@nova.protect()` scans was missing, `None` or not a string. Check `param_name` and the value passed in.

## Still stuck?

Open an issue on [GitHub](https://github.com/Nova-Hunting/nova-framework/issues) with the rule, the command you ran and the `-v` output. Remove API keys and private prompts first.
