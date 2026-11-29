---
icon: material/format-list-bulleted-square
title: Syntax reference
---

# Syntax reference

A compact reference for the rule language. For explanations and advice, read the [Rule guide](../home/rules.md).

## Rule

```yara
rule RuleName
{
    meta:
        key = "value"

    keywords:
        $word = "text"

    semantics:
        $meaning = "text" (0.6)

    llm:
        $question = "question" (0.7)

    condition:
        keywords.$word or semantics.$meaning or llm.$question
}
```

| Element | Rule |
|---|---|
| Rule name | Letters, digits and underscores |
| Sections | `meta`, `keywords`, `semantics`, `llm`, `condition`. Each at most once. `condition` is required |
| Pattern name | `$` followed by letters, digits and underscores. Give every pattern in a rule a different name |
| Comment | A line that starts with `//` or `#` |
| Several rules | Allowed in one file. Names must be unique among the rules loaded together |
| File extension | `.nov` |

## `meta`

`key = "value"` pairs. Any key is accepted.

| Key | Values | Effect |
|---|---|---|
| `severity` | `critical`, `high`, `medium`, `low` | Default SDK action: block, block, flag, allow |
| `category` | A path such as `jailbreak/roleplay` | Target of SDK policy wildcards such as `"jailbreak/*"` |

## `keywords`

| Form | Example | Matches |
|---|---|---|
| String | `$a = "system prompt"` | The text anywhere in the prompt, ignoring case |
| Regex, ignoring case | `$b = /ignore (all )?previous/i` | The pattern anywhere in the prompt |
| Regex, case-sensitive | `$c = /DAN/` | The pattern with exact case |

Strings use double or single quotes. An invalid regular expression is an error when the rule loads.

## `semantics`

```yara
semantics:
    $name = "a sentence with the meaning to look for" (0.6)
```

| Part | Rule |
|---|---|
| Pattern | A double-quoted sentence on one line |
| Threshold | Similarity from `0.0` to `1.0`. The pattern matches at or above it. Default `0.1` when omitted |
| Model | `all-MiniLM-L6-v2` |
| Requires | `pip install "nova-hunting[semantic]"` |

## `llm`: quoted checks

```yara
llm:
    $name = "A yes/no question about the prompt" (0.7)
```

| Part | Rule |
|---|---|
| Question | A double-quoted question on one line |
| Threshold | Confidence from `0.0` to `1.0`. The pattern matches when the model answers yes at or above it. Default `0.6` when omitted |
| `(0.0)` | Any yes matches |
| Answered by | The selected [LLM provider](../reference/providers.md) |

## `llm`: typed questions

```yara
llm:
    $n = noul "Question?" {
        true = "What a yes means"
        false = "What a no means"
        threshold = 0.75
    }

    $c = choice "Question?" {
        options = {
            first = "Description of the first option"
            second = "Description of the second option"
        }
        match = ["second"]
        min_confidence = 0.60
    }

    $s = score "Question?" {
        levels = ["Lowest level", "Middle level", "Highest level"]
        threshold = 1.5
        min_confidence = 0.60
    }
```

| Form | Required | Optional | Matches when |
|---|---|---|---|
| `noul` | `true`, `false`, `threshold` (0 to 1) | none | Probability of yes is at or above `threshold` |
| `choice` | `options` (2 to 10), `match` | `min_confidence` (0 to 1) | The chosen option is in `match` |
| `score` | `levels` (2 to 10), `threshold` (0 to last level number) | `min_confidence` (0 to 1) | The score is at or above `threshold` |

- One setting per line. Lists use commas and may end with one.
- Option names use letters, digits and underscores.
- Quoted checks and typed questions share the `llm` section, so their names must differ.
- Typed questions must be enabled. See [Typed questions](typed-questions.md).

## `condition`

### References

| Form | Meaning |
|---|---|
| `keywords.$name` | One keyword pattern |
| `semantics.$name` | One semantic pattern |
| `llm.$name` | One LLM check or typed question |
| `$name` | A pattern by name alone, without its section |

### Operators

| Operator | Meaning |
|---|---|
| `a and b` | Both true |
| `a or b` | At least one true |
| `not a` | `a` is false |
| `( )` | Grouping |

Operators are lowercase. Precedence, tightest first: `not`, `and`, `or`.

### Wildcards and counts

Shown for `keywords`. The same forms work for `semantics` and `llm`.

| Form | True when |
|---|---|
| `keywords.*` | Any keyword pattern matches |
| `any of keywords.*` or `any of keywords` | Any keyword pattern matches |
| `all of keywords.*` or `all of keywords` | Every keyword pattern matches |
| `2 of keywords.*` | At least 2 keyword patterns match |
| `keywords.$prefix*` | Any keyword pattern whose name starts with `$prefix` matches |
| `any of keywords.$prefix*` | Same as above |
| `all of keywords.$prefix*` | Every one of those matches |
| `2 of keywords.$prefix*` | At least 2 of those match |
| `any of ($prefix*)` | Any pattern in any section whose name starts with `$prefix` matches |
| `all of ($prefix*)`, `2 of ($prefix*)` | Every one, or at least 2, of those match |

## Evaluation

| Topic | Behaviour |
|---|---|
| Order | Keywords, then semantics, then LLM checks |
| Short-circuit | A check is skipped when it can no longer change the result |
| Text normalisation | The Python SDK normalises Unicode look-alike characters, such as full-width letters, before matching. `novarun` matches the text as given |
| A quoted check cannot run | The rule does not match. The result carries a warning |
| A typed question cannot be answered | The rule is incomplete. See [Unknown answers](typed-questions.md#unknown-answers-and-incomplete-scans) |

## Errors when a rule loads

| Message contains | Cause |
|---|---|
| `must have a condition section` | The rule has no `condition` |
| `must specify at least one of` | The rule has a condition but no `keywords`, `semantics` or `llm` section |
| `Duplicate section` | A section appears twice in one rule |
| `Unknown section` | A section name other than the five above |
| `The 'sys1:' section was removed` (also `decision`, `jev`, `detection`) | Move the declarations under `llm:` and use `llm.$name` |
| `Invalid regex pattern` | A keyword regular expression does not compile |
| `Duplicate variable` | A pattern name is used twice in the rule |
| `Unclosed string` | A quote is missing its closing quote, or a quoted pattern continues on the next line |
| `undefined variable` or `Undeclared reference` | The condition names a pattern that does not exist |
| `Duplicate rule name loaded` | Two loaded rules share a name (SDK) |
