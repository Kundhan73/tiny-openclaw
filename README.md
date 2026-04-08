# Tiny OpenClaw 🦞

A minimal autonomous AI agent inspired by OpenClaw, built from scratch. Runs as a Telegram bot powered by Claude.

## Project Structure

```
tiny-openclaw/
├── main.py                        # Entry point — wires everything together
├── agent_runtime.py               # ReAct loop — calls Claude and executes tools
├── context_builder.py             # Builds the system prompt from SOUL + skills + memory
├── session_manager.py             # Tracks per-user conversation history
├── memory_store.py                # Persistent key-value memory (saved to MEMORY.json)
├── skill_loader.py                # Dynamically loads skills from the /skills folder
├── telegram_channel.py            # Telegram bot interface
├── SOUL.md                        # The agent's personality and rules
├── .env                           # Your API keys (never commit this!)
├── requirements.txt               # Python dependencies
└── skills/
    ├── datetime/
    │   ├── SKILL.md               # Skill metadata (name + description)
    │   └── handler.py             # Tool definitions + execute function
    ├── memory_work/
    │   ├── SKILL.md
    │   └── handler.py
    └── browser_use/
        ├── SKILL.md
        └── handler.py
```

## Setup

### 1. Prerequisites

- Python 3.10+
- [uv](https://github.com/astral-sh/uv) (recommended) or pip
- An [Anthropic API key](https://console.anthropic.com/)
- A Telegram bot token from [@BotFather](https://t.me/BotFather)

### 2. Create and activate a virtual environment

```bash
# Using uv (recommended)
uv venv
source .venv/bin/activate   # Mac/Linux
# .venv\Scripts\activate    # Windows

# Or using standard Python
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
# Using uv
uv pip install httpx python-dotenv python-telegram-bot playwright

# Or using pip
pip install -r requirements.txt
```

### 4. Install the Chromium browser (for the browser_use skill)

```bash
playwright install chromium
```

### 5. Configure your `.env` file

Edit the `.env` file in the project root and fill in your keys:

```env
ANTHROPIC_API_KEY=sk-ant-...
MODEL_PROVIDER=anthropic
MODEL_NAME=claude-opus-4-6
TELEGRAM_BOT_TOKEN=your-telegram-bot-token
```

### 6. Run the agent

```bash
uv run main.py
# or
python main.py
```

## How It Works

1. **Telegram** receives a user message and passes it to the agent
2. **SessionManager** loads/creates the conversation history for that user
3. **ContextBuilder** assembles a system prompt from `SOUL.md` + loaded skills + saved memory
4. **AgentRuntime** sends everything to Claude and runs a ReAct loop:
   - If Claude wants to use a tool → **SkillLoader** executes it and feeds the result back
   - If Claude returns a final answer → it's sent back to the user via Telegram
5. **Memory** and **Sessions** are saved to disk as JSON files

## Adding New Skills

Create a new folder under `skills/` with two files:

**`SKILL.md`** — metadata:
```markdown
---
name: my_skill
description: What this skill does (shown to the agent).
---
```

**`handler.py`** — logic:
```python
tools = [
    {
        "name": "my_tool",
        "description": "What this tool does.",
        "parameters": {
            "type": "object",
            "properties": {
                "input": {"type": "string", "description": "Some input"}
            },
            "required": ["input"],
        },
    }
]

async def execute(tool_name, tool_input, context):
    if tool_name == "my_tool":
        return {"result": f"You said: {tool_input['input']}"}
    return {"error": f"Unknown tool: {tool_name}"}
```

The skill is automatically picked up on the next run — no changes to core files needed.
