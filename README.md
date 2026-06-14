lan

## Troubleshooting

### Import Errors

If you encounter import errors when running the project, install the missing packages using `uv add`:

| Error | Fix |
|-------|-----|
| `Import "IPython.display" could not be resolved` | `uv add ipython` |
| `Import "nest_asyncio" could not be resolved` | `uv add nest-asyncio` |
| `Import "langchain_community.agent_toolkits" could not be resolved` | `uv add langchain-community` |
| `Import "langchain_community.tools.playwright.utils" could not be resolved` | `uv add langchain-community` |

To install all dependencies at once:

```bash
uv add ipython nest-asyncio langchain-community beautifulsoup4 lxml
```

### Runtime Errors

#### `ImportError: cannot import name 'Tool' from 'langchain.agents'`

`Tool` has moved in newer versions of LangChain. Update the import in your code:

```python
# Old (broken)
from langchain.agents import Tool

# Fixed
from langchain_core.tools import Tool
```

#### `BrowserType.launch: Executable doesn't exist` / Playwright browsers not found

Playwright requires browser binaries to be downloaded separately after installing the package. Run:

```bash
playwright install chromium
```

Or to install all browsers:

```bash
playwright install
```

#### `ImportError: No module named 'bs4'` / `FeatureNotFound: lxml`

The `extract_text` Playwright tool requires `beautifulsoup4` and `lxml`:

```bash
uv add beautifulsoup4 lxml
```

#### `TypeError: ChatInterface.__init__() got an unexpected keyword argument 'type'`

The `type` argument was removed from `gr.ChatInterface` in Gradio 6.x. Remove it:

```python
# Old (broken)
gr.ChatInterface(chat, type="messages").launch()

# Fixed
gr.ChatInterface(chat).launch()
```

#### `TypeError: _patch_asyncio.<locals>.run() got an unexpected keyword argument 'loop_factory'`

`nest_asyncio` patches `asyncio.run()` globally but doesn't support the `loop_factory` kwarg used by uvicorn/Gradio on Python 3.12+. Remove `nest_asyncio` entirely and use `asyncio.run()` directly for async tasks instead:

```python
# Remove these lines:
import nest_asyncio
nest_asyncio.apply()

# Replace:
asyncio.get_event_loop().run_until_complete(run_browser_tasks())
# With:
asyncio.run(run_browser_tasks())
```

