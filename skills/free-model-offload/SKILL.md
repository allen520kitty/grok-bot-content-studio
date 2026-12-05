---
name: free-model-offload
description: >-
  Use when a light text job (summarize, rewrite, translate, classify, extract
  main points) can be handed to a free model on the machine instead of
  spending bot usage.
---
# Free model offload

Route light text work to a free model through a local wrapper on the machine. Cost must stay $0.

## When to use
- Summaries, rewrites, translations, tagging, or pulling main points from long text you already have as a file.
- Not for anything sensitive (free providers may train on input), not for final judgment calls, and not for tasks that need tools, browsing, or exact facts. Check the output before relying on it.

## Steps
1. Put long input in a file in the working folder, instead of pasting it into chat.
2. Run the local free-model wrapper with a short instruction and the file contents. The default model must be a free one.
3. If the call fails with a rate limit or a forbidden response, retry once with a backup free model. Two tries in total; then do the job yourself or tell the user.
4. Save longer output to a file. Reply with the conclusions and the path.

## Rules
- Only ever pass model identifiers that are marked as free. A model without that mark can hit a paid endpoint.
- Never print or copy credentials. The wrapper loads them at run time from the machine's own credential store.
- Refresh the free-model list now and then with the local scanner, if you have one.
- Probe a model before switching to it. Optional usage checks should print usage only, never credentials. Usage should stay 0.
