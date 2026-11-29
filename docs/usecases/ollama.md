---
title: Ollama history
---

# Hunt in Ollama history

[Ollama](https://ollama.com) runs open models on your own machine. Its command-line chat keeps a history of the prompts you typed.

## Scan the history file

The history is a text file with one prompt per line, at `~/.ollama/history`. That is the format NOVA reads, so no conversion is needed:

```bash
novarun -r nova-rules/jailbreak.nov -f ~/.ollama/history
```

## Keep everything local

If your rules have LLM checks, run them on an Ollama model too, so no prompt leaves the machine:

```bash
novarun -r nova-rules/jailbreak.nov -f ~/.ollama/history -l ollama -m llama3
```

!!! note
    The history file records prompts typed into `ollama run`. Prompts sent to the Ollama API by other applications are not in it; log those in the application that sends them.
