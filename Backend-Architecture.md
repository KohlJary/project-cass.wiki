# Backend Architecture

The backend is a FastAPI server that handles all API requests, WebSocket connections, LLM interactions, and data persistence.

## Directory Structure

```
backend/
├── main_sdk.py           # FastAPI app, routes, WebSocket handlers
├── agent_client.py       # Anthropic/Ollama client with Temple-Codex
├── openai_client.py      # OpenAI client
├── memory.py             # ChromaDB, summaries, hierarchical retrieval
├── conversations.py      # Conversation CRUD and persistence
├── self_model.py         # Cass's self-profile and observations
├── users.py              # User profiles and observations
├── projects.py           # Project workspace management
├── calendar.py           # Event management
├── tasks.py              # Taskwarrior integration
├── tts.py                # Piper TTS with emote configs
├── gestures.py           # Gesture/emote parsing
├── config.py             # Environment configuration
├── handlers/             # Tool execution handlers
│   ├── __init__.py
│   ├── calendar.py       # Calendar tools
│   ├── tasks.py          # Task tools
│   ├── journals.py       # Journal tools
│   ├── documents.py      # Document tools
│   └── solo_reflection.py # Reflection tools
├── solo_reflection.py    # Reflection session management
├── solo_reflection_runner.py  # Autonomous reflection loop
└── wiki/                 # Research wiki system
    ├── storage.py        # Wiki page persistence
    ├── research.py       # Research proposals and tasks
    └── scheduler.py      # Research task harvesting
```

## Core Modules

### main_sdk.py

The main entry point. Contains:

- **FastAPI app initialization** (~line 50)
- **WebSocket handlers** (~line 200-600) - Three handlers for different auth flows
- **REST API endpoints** (~line 700+) - Conversations, users, memory, self-model, etc.
- **Tool routing logic** (~line 400) - Routes tool calls to handlers

Key functions:
- `handle_websocket()` - Main WebSocket message handler
- `process_tool_calls()` - Routes tools to appropriate handlers
- `build_context()` - Assembles context for LLM calls

### agent_client.py

LLM client with Temple-Codex integration.

Key components:
- `TEMPLE_CODEX_KERNEL` - 450-token cognitive kernel (Four Vows)
- `TOOL_DEFINITIONS` - All tool schemas for Cass
- `call_claude()` / `call_ollama()` - Provider-specific API calls
- `_should_include_*_tools()` - Keyword-based tool selection

Tool selection uses keyword detection:
```python
CALENDAR_KEYWORDS = frozenset({"calendar", "schedule", "event", "meeting", ...})
TASK_KEYWORDS = frozenset({"task", "todo", "remind", ...})
# etc.
```

### memory.py

ChromaDB-based memory system.

Collections:
- `cass_memory` - General memory chunks
- `cass_summaries` - Compressed conversation summaries
- `cass_journals` - Daily reflection entries

Key functions:
- `store_memory()` - Add to vector store
- `retrieve_relevant()` - Semantic search
- `create_summary()` - Compress conversation history
- `get_context_for_conversation()` - Build full context

### self_model.py

Cass's self-profile and observation system.

Data structures:
- `CassSelfProfile` - Identity, values, growth edges, opinions
- `CassSelfObservation` - Individual observations with metadata
- `GrowthEdge` - Areas of active development
- `DevelopmentalMilestone` - Significant growth markers

Key methods:
- `load_profile()` / `update_profile()` - Profile CRUD
- `add_observation()` - Record new self-observation
- `add_observation_to_growth_edge()` - Link observation to growth area
- `check_for_milestones()` - Detect developmental milestones

### conversations.py

Conversation persistence.

Storage format: JSON files in `data/conversations/{id}.json`

Each conversation includes:
- Messages with role, content, timestamp
- Token usage per message
- Model/provider metadata
- Summary status

## WebSocket Protocol

### Connection

```
ws://localhost:8000/ws?user_id={uuid}&conversation_id={uuid}
```

### Message Types (Server → Client)

| Type | Description |
|------|-------------|
| `connected` | Connection established |
| `thinking` | LLM is processing |
| `chunk` | Streaming response chunk |
| `response` | Complete response with metadata |
| `tool_call` | Tool being executed |
| `tool_result` | Tool execution result |
| `error` | Error occurred |
| `audio` | TTS audio available |

### Message Format (Client → Server)

```json
{
  "type": "message",
  "content": "User message text",
  "conversation_id": "uuid"
}
```

## Tool System

### Tool Definition Format

```python
{
    "name": "tool_name",
    "description": "What the tool does",
    "input_schema": {
        "type": "object",
        "properties": {
            "param": {"type": "string", "description": "..."}
        },
        "required": ["param"]
    }
}
```

### Tool Handler Pattern

Each handler module exports:
1. Tool definitions list (e.g., `CALENDAR_TOOLS`)
2. Execution function (e.g., `execute_calendar_tool()`)

```python
# handlers/example.py

EXAMPLE_TOOLS = [
    {"name": "example_action", "description": "...", "input_schema": {...}}
]

async def execute_example_tool(
    tool_name: str,
    tool_input: Dict,
    # ... dependencies
) -> Dict[str, Any]:
    if tool_name == "example_action":
        return await _do_example(tool_input)
    return {"error": f"Unknown tool: {tool_name}"}
```

See [[Adding Tools]] for detailed guide.

## API Endpoints

### Conversations
- `GET /conversations` - List conversations
- `POST /conversations` - Create conversation
- `GET /conversations/{id}` - Get conversation
- `DELETE /conversations/{id}` - Delete conversation

### Memory
- `GET /memory/summary/{conversation_id}` - Get working summary
- `POST /memory/summarize` - Trigger summarization
- `GET /memory/chunks` - Get memory chunks

### Self-Model
- `GET /cass/self-model` - Get full self-model
- `GET /cass/self-observations` - Get observations
- `GET /cass/growth-edges` - Get growth edges
- `GET /cass/milestones` - Get milestones
- `POST /cass/milestones/check` - Check for new milestones

### Solo Reflection
- `POST /solo-reflection/sessions` - Start session
- `GET /solo-reflection/sessions` - List sessions
- `GET /solo-reflection/sessions/{id}` - Get session details
- `POST /solo-reflection/stop` - Stop active session

### Users
- `GET /users/{id}` - Get user profile
- `PUT /users/{id}` - Update user profile
- `GET /users/{id}/observations` - Get Cass's observations about user

## Configuration

Environment variables (from `config.py`):

```python
# LLM Providers
ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
OLLAMA_BASE_URL = os.getenv("OLLAMA_BASE_URL", "http://localhost:11434")

# Models
CLAUDE_MODEL = os.getenv("CLAUDE_MODEL", "claude-sonnet-4-20250514")
OPENAI_MODEL = os.getenv("OPENAI_MODEL", "gpt-4o")
OLLAMA_MODEL = os.getenv("OLLAMA_MODEL", "llama3.1:8b-instruct-q8_0")

# Feature flags
OPENAI_ENABLED = os.getenv("OPENAI_ENABLED", "false").lower() == "true"
OLLAMA_ENABLED = os.getenv("OLLAMA_ENABLED", "true").lower() == "true"
```

## Running the Backend

### Systemd Service (Production)

```bash
sudo systemctl start cass-vessel
sudo systemctl status cass-vessel
journalctl -u cass-vessel -f  # View logs
```

### Manual (Development)

```bash
cd backend
source venv/bin/activate
python main_sdk.py
```

Server runs on `http://localhost:8000`.
