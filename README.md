# Sidekick Playwright

AI Sidekick app built with LangGraph, LangChain tools, Playwright, and Gradio.

## What this project does

- Provides a Sidekick chat UI in Gradio.
- Uses Playwright-powered tools for web interaction tasks.
- Includes a live USD to INR exchange-rate tool.
- Uses an evaluator loop to check whether the success criteria is met.

## Quick start

1. Create and activate a Python environment.
2. Install dependencies.
3. Install Playwright browser binaries.
4. Run the app.

### Windows commands

```powershell
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install -e .
python -m playwright install chromium
python main.py
```

App URL is printed in terminal, typically:

- http://127.0.0.1:7860

## Environment

Create a `.env` file with required keys, for example:

```env
OPENAI_API_KEY=your_key_here
```

## Sidekick guide

For a focused guide on Sidekick behavior, inputs, and troubleshooting, see [sidekick.md](sidekick.md).

## Troubleshooting

### Playwright browsers not found

```powershell
python -m playwright install chromium
```

### Port already in use

Stop previous app process, then restart.

### Graph recursion or timeout response in UI

Use clearer success criteria and simpler task wording. If needed, click Reset and retry.

