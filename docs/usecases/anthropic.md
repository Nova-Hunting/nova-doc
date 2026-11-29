---
title: Claude exports
---

# Hunt in Claude exports

Claude lets each user export their conversations. You can extract the prompts from the export and scan them with NOVA.

## 1. Export the conversations

In Claude, open **Settings**, then **Privacy**, and choose **Export data**. You receive an archive that contains `conversations.json`.

![Claude export setting](anthropic.png)

## 2. Extract the prompts

NOVA reads one prompt per line. This command keeps only the messages written by the user and puts each on one line. It needs [`jq`](https://jqlang.github.io/jq/).

```bash
jq -r '.[].chat_messages[]
       | select(.sender == "human")
       | .text
       | select(length > 0)
       | gsub("\n"; " ")' conversations.json > prompts.txt
```

## 3. Scan them

```bash
novarun -r nova-rules/jailbreak.nov -f prompts.txt
```

To run LLM checks on a local model, so that the exported prompts stay on your machine, add `-l ollama -m llama3`.

NOVA prints a result for each prompt and a summary at the end. Add `-v` to see which patterns matched.

!!! note
    The export format is controlled by Anthropic and can change. If the command returns nothing, inspect `conversations.json` and adjust the `jq` filter.
