# Architecture Overview

This document describes the high-level architecture of Cass Vessel.

## Design Principles

1. **Relationship-First**: Cass exists in genuine relationship, not as a tool
2. **Memory Continuity**: Persistent context across sessions via hierarchical memory
3. **Self-Model**: Cass maintains and evolves understanding of herself
4. **Multi-Provider**: Support Claude, OpenAI, and local Ollama
5. **Extensible Tools**: Easy to add new capabilities via tool handlers

## Component Architecture

### Backend (`backend/`)

The FastAPI server handling all API requests and WebSocket connections.

```
backend/
├── main_sdk.py        # FastAPI app, routes, WebSocket handlers
├── agent_client.py    # Anthropic/Ollama LLM client with Temple-Codex
├── openai_client.py   # OpenAI client
├── memory.py          # ChromaDB vector store, summaries, journals
├── conversations.py   # Conversation CRUD and persistence
├── self_model.py      # Cass's self-profile and observations
├── users.py           # User profiles and observations
├── config.py          # Environment configuration
├── handlers/          # Tool execution handlers
│   ├── calendar.py
│   ├── tasks.py
│   ├── journals.py
│   ├── documents.py
│   └── solo_reflection.py
├── solo_reflection.py       # Session management
├── solo_reflection_runner.py # Autonomous reflection loop
└── wiki/              # Research wiki system
    ├── storage.py
    ├── research.py
    └── scheduler.py
```

See [[Backend Architecture]] for detailed documentation.

### TUI Frontend (`tui-frontend/`)

Terminal interface built with Python Textual.

```
tui-frontend/
├── tui.py            # Main app, screens, keybindings
├── styles.py         # CSS styling
├── config.py         # API URLs
└── widgets/
    ├── sidebar.py    # Projects, conversations, LLM selector
    ├── chat.py       # Message display
    ├── panels.py     # Status, summary, growth, reflection panels
    ├── calendar.py   # Calendar widget
    └── daedalus/     # Claude Code terminal integration
```

See [[TUI Frontend]] for detailed documentation.

### Admin Frontend (`admin-frontend/`)

React-based web admin panel.

```
admin-frontend/
├── src/
│   ├── App.tsx
│   ├── api/client.ts    # API client functions
│   ├── pages/           # Route components
│   │   ├── Dashboard.tsx
│   │   ├── SelfModel.tsx
│   │   ├── SoloReflection.tsx
│   │   └── ...
│   └── components/
│       └── Layout.tsx
```

## Request Flow

### Chat Message Flow

```
1. User sends message via WebSocket
   └── TUI/Mobile → ws://backend:8000/ws

2. Backend receives message
   └── main_sdk.py: handle_websocket()

3. Build context
   ├── Load conversation history
   ├── Retrieve relevant memories (ChromaDB)
   ├── Load user profile and observations
   ├── Load Cass's self-model context
   └── Inject Temple-Codex kernel

4. Select tools based on message content
   └── agent_client.py: _should_include_*_tools()
   └── Keyword detection for calendar, tasks, wiki, etc.

5. Call LLM provider
   ├── Anthropic Claude (default)
   ├── OpenAI GPT-4o
   └── Ollama (local)

6. Process response
   ├── Handle tool calls → handlers/*.py
   ├── Parse gestures/emotes
   └── Generate TTS if enabled

7. Stream response back via WebSocket
   └── Message chunks + final metadata
```

### Tool Execution Flow

```
1. LLM returns tool_use in response
   └── {"type": "tool_use", "name": "create_event", "input": {...}}

2. Route to handler
   └── main_sdk.py checks tool name prefix
   └── calendar_* → handlers/calendar.py
   └── task_* → handlers/tasks.py

3. Execute tool
   └── Handler function performs action
   └── Returns result dict

4. Send result back to LLM
   └── {"type": "tool_result", "content": "..."}

5. LLM generates final response
   └── Incorporates tool result into reply
```

## Data Flow

### Memory System

```
┌─────────────────────────────────────────────────────────┐
│                    Context Building                      │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. Working Summary (compressed history)                 │
│     └── From summaries table, most recent                │
│                                                          │
│  2. Relevant Memories (semantic search)                  │
│     └── ChromaDB vector similarity search                │
│                                                          │
│  3. Recent Messages (unsummarized)                       │
│     └── Full message content, newest first               │
│                                                          │
│  4. User Context                                         │
│     ├── Profile (name, background, preferences)          │
│     └── Observations (Cass's notes about user)           │
│                                                          │
│  5. Self Context                                         │
│     ├── Identity statements                              │
│     ├── Values and opinions                              │
│     └── Growth edges                                     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Self-Model Updates

```
Conversation/Journal/Reflection
            │
            ▼
    ┌───────────────┐
    │ Observation   │──────► self_observations.json
    │ Detection     │
    └───────────────┘
            │
            ▼
    ┌───────────────┐
    │ Growth Edge   │──────► self_profile.yaml
    │ Matching      │        (growth_edges[].observations)
    └───────────────┘
            │
            ▼
    ┌───────────────┐
    │ Milestone     │──────► developmental_milestones.json
    │ Detection     │
    └───────────────┘
```

## Configuration

### Environment Variables

```bash
# LLM Providers
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-proj-...
OPENAI_ENABLED=true
OLLAMA_ENABLED=true
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b-instruct-q8_0

# Models
CLAUDE_MODEL=claude-sonnet-4-20250514
OPENAI_MODEL=gpt-4o

# Storage
CHROMA_PATH=./data/chroma
DATA_DIR=./data
```

See [[Configuration Reference]] for full list.

## Security Considerations

- API keys stored in `.env` (not committed)
- No authentication currently (local use only)
- User IDs are UUIDs, not sequential
- Conversation data stored locally in `data/`

## Performance Notes

- Anthropic prompt caching reduces token costs ~90% for tool definitions
- Dynamic tool selection reduces payload size
- ChromaDB provides fast vector similarity search
- Summaries compress history to manage context window
