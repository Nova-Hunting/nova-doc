---
icon: material/api
title: SDK reference
---

# SDK reference

Every class, method and property in `nova.sdk`. For a guided introduction, read the [Python SDK](../SDK.md) page first.

```python
from nova.sdk import (
    Nova, ScanResult, RuleMatch,
    NovaPolicy, PolicyRule, Action,
    Redactor, RedactionResult,
    DecisionConfig,
    NovaBlockedError, NovaEvaluationError, NovaConfigError,
    protect, scan, scan_async,
)
```

## `Nova`

```py
Nova(
    rules_path=None,
    rules=None,
    policy=None,
    default_action=Action.FLAG,
    llm_provider=None,
    llm_model=None,
    redaction_marker="[REDACTED]",
    auto_redact=True,
    on_block=None,
    on_flag=None,
    ignore_invalid_rules=False,
    debug=False,
    *,
    decision_config=None,
    decision_evaluator=None,
)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `rules_path` | `str`, `Path` or list | `None` | A `.nov` file, a folder searched recursively, or a list of either |
| `rules` | list of `NovaRule` | `None` | Rules you parsed yourself |
| `policy` | `dict` or `NovaPolicy` | `None` | Maps rules to actions |
| `default_action` | `Action` | `Action.FLAG` | Action when nothing else applies |
| `llm_provider` | `str` | `None` | `openai`, `anthropic`, `azure`, `ollama`, `groq` or `openrouter`. OpenAI is used when `None` |
| `llm_model` | `str` | `None` | Model for the provider |
| `redaction_marker` | `str` | `"[REDACTED]"` | Replacement text for redactions |
| `auto_redact` | `bool` | `True` | Apply redaction for the `redact` action |
| `on_block` | callable | `None` | Called with the `ScanResult` when a scan is blocked |
| `on_flag` | callable | `None` | Called with the `ScanResult` when a scan is flagged |
| `ignore_invalid_rules` | `bool` | `False` | Skip rules that fail to load instead of raising |
| `debug` | `bool` | `False` | Print debug output for every scan |
| `decision_config` | `dict` or `DecisionConfig` | `None` | Settings for typed questions. Off unless `enabled` is true |
| `decision_evaluator` | object | `None` | A custom evaluator for typed questions, mainly for tests |

Raises `NovaConfigError` when a path does not exist, a rule fails to load, two rules share a name, or a named LLM provider cannot be created.

### `scan`

```py
nova.scan(text, debug=None, parallel=True, skip_llm=False, *, decision_state=None, skip_decision=False)
```

| Parameter | Default | Description |
|---|---|---|
| `text` | required | Text to scan |
| `debug` | `None` | Override the debug setting for this scan |
| `parallel` | `True` | Run model calls for several rules in parallel |
| `skip_llm` | `False` | Skip quoted LLM checks and typed questions |
| `decision_state` | `None` | JSON-compatible context passed to typed questions |
| `skip_decision` | `False` | Skip typed questions only |

Returns a [`ScanResult`](#scanresult). Raises `NovaEvaluationError` when a typed question was asked and could not be answered.

### `scan_async`

```py
await nova.scan_async(text, *, decision_state=None, skip_decision=False, skip_llm=False)
```

The same scan, run in a worker thread.

### `protect`

```py
nova.protect(
    action=Action.FLAG, severity=None, param_name="prompt",
    on_block=None, raise_on_block=True, skip_llm=False,
    *, decision_state_factory=None, skip_decision=False,
)
```

A decorator for sync and async functions.

| Parameter | Default | Description |
|---|---|---|
| `action` | `Action.FLAG` | `block`: any match blocks. `flag`: block only when the policy blocks |
| `severity` | `None` | With `action="block"`, the lowest severity that blocks |
| `param_name` | `"prompt"` | Argument to scan. Must be a string at call time |
| `on_block` | `None` | Called with the `ScanResult`; its return value replaces the function's |
| `raise_on_block` | `True` | Raise `NovaBlockedError`. When `False`, return `None` |
| `skip_llm` | `False` | Skip quoted LLM checks and typed questions |
| `decision_state_factory` | `None` | Receives a dict of the bound arguments and returns the context for typed questions |
| `skip_decision` | `False` | Skip typed questions only |

Raises `NovaConfigError` at decoration time when the function has no parameter named `param_name`. At call time, raises `NovaEvaluationError` when the argument is not a string or the scan is incomplete, and `NovaBlockedError` when blocked.

### Other methods and properties

| Member | Description |
|---|---|
| `add_rule(rule)` | Add a parsed `NovaRule`. Raises `ValueError` if the name is taken |
| `add_policy_rule(pattern, config)` | Add a policy entry, for example `nova.add_policy_rule("PII", {"action": "redact"})` |
| `set_callback(on_block=None, on_flag=None)` | Replace the callbacks |
| `rules` | A copy of the loaded rules |
| `rule_names` | Names of the loaded rules |
| `rule_count` | Number of loaded rules |
| `policy` | The `NovaPolicy` in use |

## `ScanResult`

### Outcome

| Property | Type | Description |
|---|---|---|
| `blocked` | `bool` | A match has the `block` action |
| `flagged` | `bool` | A match has the `flag` action |
| `redacted` | `bool` | Text was redacted |
| `allowed` | `bool` | `evaluation_complete` and not `blocked` |
| `clean` | `bool` | `evaluation_complete` and no matches |
| `evaluation_complete` | `bool` | `False` when a typed question a rule needed is unanswered |
| `incomplete_rules` | `dict` | Rule name to a list such as `["llm.$scope: disabled"]` |

### Text

| Property | Description |
|---|---|
| `original_text` | The text you passed in |
| `sanitized_text` | The text after redaction |
| `redactions` | Details of each redaction |

### Matches

| Property | Description |
|---|---|
| `matches` | List of [`RuleMatch`](#rulematch) |
| `match_count` | Number of matched rules |
| `blocked_rules`, `flagged_rules` | Rule names by action |
| `highest_severity` | `"critical"`, `"high"`, `"medium"`, `"low"` or `None` |
| `warnings` | Messages for checks that could not run |
| `has_warnings` | `True` when there are warnings |
| `rule_warnings` | Warnings grouped by rule name |
| `decision_results` | Typed answers: rule name, then variable |
| `decision_batches` | Request details for typed questions: model, usage, request ID |

### Methods

| Method | Description |
|---|---|
| `get_matches_by_action(action)` | Matches with a given `Action` |
| `get_matches_by_category(prefix)` | Matches whose `category` starts with the prefix |
| `get_matches_by_severity(severity)` | Matches with a given severity |
| `to_dict()` | A plain dictionary, for logging or JSON |
| `print_debug()` | Print the match details |

`bool(result)` is `True` when at least one rule matched.

## `RuleMatch`

| Field | Description |
|---|---|
| `rule_name` | Name of the rule |
| `meta` | The rule's `meta` section |
| `action` | The `Action` the policy chose |
| `severity` | The rule's severity, or `None` |
| `source_file` | The `.nov` file the rule came from |
| `matching_keywords` | Keyword patterns that matched |
| `matching_semantics` | Semantic patterns that matched |
| `matching_llm` | LLM checks that matched |
| `matching_decision` | Typed questions that matched |
| `semantic_scores` | Similarity score for each semantic pattern |
| `llm_scores` | Model confidence for each LLM check |
| `matched_patterns` | Names of every pattern that matched |

## `Action`

`Action.BLOCK`, `Action.FLAG`, `Action.REDACT`, `Action.ALLOW`. Anywhere an action is expected you can also pass the string `"block"`, `"flag"`, `"redact"` or `"allow"`.

## `NovaPolicy`

```py
NovaPolicy(rules=None, default_action=Action.FLAG, severity_actions=None)
```

| Parameter | Description |
|---|---|
| `rules` | Dict of policy key to config. A config is `{"action": ...}`, optionally with `message` and `callback`, or just the action string |
| `default_action` | Fallback action |
| `severity_actions` | Dict of severity to action. Default: `critical` and `high` block, `medium` flags, `low` allows |

| Method | Description |
|---|---|
| `add_rule(pattern, config)` | Add a policy entry |
| `get_action_for_match(rule_name, rule_meta)` | The `PolicyRule` that applies to a rule |
| `set_severity_action(severity, action)` | Change one severity default |
| `set_default_action(action)` | Change the fallback action |

Policy keys are matched in this order: exact rule name, name prefix, category (`"name/*"`), severity default, `default_action`.

## `Redactor`

```py
Redactor(marker="[REDACTED]", preserve_length=False, custom_markers=None)
```

| Method | Description |
|---|---|
| `redact_patterns(text, patterns, category="general")` | Redact text matching a list of regular expressions |
| `redact_pii(text, pii_types=None)` | Redact built-in types: `email`, `phone`, `ssn`, `credit_card`, `ip_address`, `api_key`, `password` |
| `redact_all(text, patterns=None, include_pii=True, pii_types=None)` | Both of the above |

Each returns a `RedactionResult` with `text` (the cleaned text) and `redactions` (what was removed).

## `DecisionConfig`

Settings for [typed questions](../rules/typed-questions.md). Pass an instance or a plain dict as `decision_config`.

```python
DecisionConfig(enabled=True, provider="openrouter", model="typesafe/jev-1.14")
```

The fields, defaults and limits are listed in [Configuration](../reference/configuration.md#typed-questions).

## Standalone functions

These create or reuse a `Nova` object for you.

```python
from nova.sdk import protect, scan, scan_async

@protect(rules_path="nova-rules/", action="block")
def chat(prompt: str) -> str:
    return call_your_model(prompt)

result = scan("text", rules_path="nova-rules/")
```

| Function | Description |
|---|---|
| `protect(rules_path=None, policy=None, action=..., ...)` | Standalone decorator. Also accepts `nova_instance`, `llm_provider`, `llm_model` and the decision options |
| `scan(text, rules_path=None, policy=None, nova_instance=None, ...)` | One-off scan |
| `scan_async(text, ...)` | Async one-off scan |
| `set_default_nova(nova)` | Set the `Nova` object used when no `rules_path` or `policy` is given |
| `get_default_nova()` | Return that object |

Passing `rules_path` builds a new `Nova` object on each call to `scan`. For repeated scans, create one `Nova` object and reuse it.

## Exceptions

| Exception | Raised when | Useful attributes |
|---|---|---|
| `NovaBlockedError` | A protected function is blocked | `result`, `message` |
| `NovaEvaluationError` | A typed question could not be answered, or a protected function's argument is not a string | `result` (what was found), `causes` (list of reasons) |
| `NovaConfigError` | Rules cannot be loaded, a provider cannot be created, or `protect()` is misconfigured | |
| `NovaSDKError` | Base class of `NovaBlockedError` and `NovaConfigError` | |

```python
from nova.sdk import NovaBlockedError, NovaEvaluationError

try:
    answer = chat(user_input)
except NovaBlockedError as error:
    answer = "I can't help with that."
    log.warning("blocked by %s", error.result.blocked_rules)
except NovaEvaluationError as error:
    answer = "The request could not be checked. Please try again."
    log.error("incomplete evaluation: %s", error.causes)
```

`NovaEvaluationError` is not a subclass of `NovaSDKError`. Catch it by name.
