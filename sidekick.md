# Sidekick README

This document describes how to use the Sidekick app in this repository.

## Overview

The app accepts:

- A user request
- A success criteria string

It then runs a worker-evaluator loop:

1. Worker tries to solve the task and may call tools.
2. Evaluator checks if success criteria is met.
3. Loop continues until criteria is met, user input is needed, or safety limits are reached.

## Inputs in UI

### Your request to your sidekick

Use a clear action request, for example:

- "Get the latest USD to INR exchange rate and include source update time."
- "Open a page and summarize the headline."

### What are your success criteria?

Define what a good answer must include, for example:

- "Must provide a numeric exchange rate and timestamp."
- "Must include 3 bullet points from the page."

If left empty, the app uses a default completion criterion.

## Runtime guardrails

The app includes:

- Recursion limit to avoid endless loops
- Timeout limit for long-running requests
- Friendly fallback messages for runtime errors

## Common issues

### 400 tool-call sequencing error

Cause:

- A stale or invalid message sequence where an assistant tool call is not followed by tool output.

Fix:

- Restart the app.
- Click Reset before retrying.
- Use the latest code where checkpoint persistence is disabled for request flow.

### Recursion limit reached

Cause:

- Task is too broad or success criteria is hard to satisfy.

Fix:

- Use narrower success criteria.
- Ask a smaller, more direct request.

### Timeout reached

Cause:

- Tool calls or model steps exceed runtime budget.

Fix:

- Retry with a simpler prompt.
- Reduce scope of the task.

## Run commands

```powershell
python -m pip install -e .
python -m playwright install chromium
python main.py
```
