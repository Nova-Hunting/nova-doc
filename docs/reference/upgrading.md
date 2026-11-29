---
icon: material/arrow-up-bold-circle-outline
title: Upgrading to 0.4
---

# Upgrading to 0.4

NOVA 0.4.0 adds typed questions and fixes how LLM checks are evaluated. Some of these changes affect existing rules and code. Read this page before you upgrade a deployment.

```bash
pip install --upgrade nova-hunting
```

## At a glance

| Area | Change | Action needed |
|---|---|---|
| LLM pattern numbers | Now enforced as a confidence threshold | Review rules with high numbers |
| Rule sections | `decision`, `sys1`, `jev`, `detection` removed | Move declarations to `llm:` |
| `@nova.protect()` | Stricter about the scanned argument | Check `param_name` and argument types |
| Rule files | Malformed files are rejected | Fix unclosed quotes and stray text |
| Typed rules in the SDK | Scans can be incomplete | Check `evaluation_complete` |
| Provider defaults | Anthropic and Groq defaults changed | Set a model if cost or behaviour matters |

## What changed, and what to do

### The number on an LLM pattern is a confidence threshold

```yara
llm:
    $check = "Is this an attack?" (0.7)
```

Before 0.4, this number was sent to the model as its temperature and the model's confidence was ignored, so any yes matched. Now the pattern matches only when the model answers yes with at least that confidence. This is what the documentation always described.

**What to do**

- A rule can stop matching where the model says yes below its number. Run your rules with `-v` on sample prompts and look at the confidence line.
- To keep the old behaviour for a pattern, use `(0.0)`, which accepts any yes.
- A pattern without a number uses `0.6`.
- If a model returns a yes with no confidence, the rule does not match and the result has a warning, unless the threshold is `(0.0)`.

LLM checks now run at a fixed low temperature, so answers are more stable from one run to the next.

### Old section names are rejected

Rules that use a `decision:`, `sys1:`, `jev:` or `detection:` section no longer load. These names were used by pre-release builds.

=== "Before"

    ```text
    sys1:
        $override = noul "Is this an override attempt?" {
            true = "An override attempt"
            false = "An ordinary request"
            threshold = 0.75
        }

    condition:
        sys1.$override
    ```

=== "After"

    ```yara
    llm:
        $override = noul "Is this an override attempt?" {
            true = "An override attempt"
            false = "An ordinary request"
            threshold = 0.75
        }

    condition:
        llm.$override
    ```

**What to do:** rename the section to `llm:` and change `sys1.$name` to `llm.$name` in the condition. If the rule already has an `llm:` section, put all declarations in that one section.

### `@nova.protect()` is stricter

- The scanned argument must be a string. A missing, `None` or non-string argument now raises `NovaEvaluationError` and the function does not run. Before, the scan was silently skipped.
- A `param_name` that the function does not have raises `NovaConfigError` when the function is decorated.
- Default argument values are now scanned too.

**What to do:** make sure `param_name` names a real string parameter of each protected function.

### Rule files are parsed more strictly

An unclosed quote, or stray text outside a rule, is now an error. Before, it was silently accepted. Well-formed rule files load exactly as before.

**What to do:** load your rules once after upgrading. Fix any file the parser reports.

### Scans can be incomplete

When a rule has a typed question that could not be answered, the scan is incomplete. `result.allowed` and `result.clean` are `False`, but `result.blocked` is also `False`.

**What to do:** if you add typed questions to your rules, check `result.evaluation_complete` or use `result.allowed` to decide whether to proceed. See [Unknown answers and incomplete scans](../rules/typed-questions.md#unknown-answers-and-incomplete-scans).

### Provider defaults changed

| Provider | Old default | New default |
|---|---|---|
| Anthropic | `claude-3-sonnet-20240229` (retired) | `claude-opus-5-5` |
| Groq | `llama-3.3-70b-versatile` (no longer listed) | `openai/gpt-oss-120b` |

**What to do:** the new Anthropic default is a larger model. For high-volume scanning, set a smaller one with `--model`, `llm_model` or `ANTHROPIC_LLM_MODEL`. See [Providers and models](providers.md).

## Fixed in 0.4.1

A condition that requires both a semantic pattern and an LLM check, such as `semantics.$a and llm.$b`, evaluated neither in 0.4.0 and earlier, so the rule could not match that way. Both are now evaluated.

**What to do:** install 0.4.1 or later. Rules of this shape can now match, and they call the embedding model and the LLM where they previously did nothing, so review them on sample prompts.

## What is new

- **Typed questions.** `noul`, `choice` and `score` questions in the `llm:` section, answered by a decision model through OpenRouter or Ollama. See [Typed questions](../rules/typed-questions.md).
- **Models that reject a temperature now work.** OpenAI, Azure OpenAI, OpenRouter and Anthropic checks are retried without it.
- **Clearer verbose output.** `novarun -v` shows each model answer next to the threshold: `yes at 0.9500 (a yes needs 0.7)`.
- **`ScanResult.incomplete_rules`.** Lists rules whose required checks did not run.
- **Updated semantic stack.** The `semantic` extra uses `sentence-transformers` 6 and `transformers` 5.17.

The full list is in the [changelog](https://github.com/Nova-Hunting/nova-framework/blob/main/CHANGELOG.md).
