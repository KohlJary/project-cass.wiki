# Conversations

The conversation system manages chat history, persistence, and multi-user support. Each conversation is stored as a separate JSON file with full message history and metadata.

## Overview

Conversations provide:
- **Persistent chat history** across sessions
- **Per-user isolation** - users see only their conversations
- **Project association** - conversations can belong to projects
- **Summarization tracking** - coordinates with memory system
- **Token/model metadata** - tracks LLM usage per message

## Data Model

### Message

```python
@dataclass
class Message:
    role: str           # "user" or "assistant"
    content: str        # Message text
    timestamp: str      # ISO format
    animations: List[Dict]  # Gesture/emote data
    excluded: bool      # Skip in summarization
    user_id: str        # For user messages

    # Assistant message metadata
    input_tokens: int
    output_tokens: int
    provider: str       # "anthropic", "openai", "local"
    model: str          # "claude-sonnet-4-20250514", etc.
```

### Conversation

```python
@dataclass
class Conversation:
    id: str                     # UUID
    title: str                  # Auto-generated from first message
    created_at: str             # ISO timestamp
    updated_at: str             # ISO timestamp
    messages: List[Message]

    # Summarization tracking
    last_summary_timestamp: str
    messages_since_last_summary: int

    # Associations
    project_id: str             # Optional project
    user_id: str                # Owner
    working_summary: str        # Compressed context
```

## Storage

### File Structure

```
data/conversations/
├── index.json              # Metadata index
├── {uuid-1}.json           # Conversation file
├── {uuid-2}.json
└── ...
```

### Index File

The index tracks all conversations for fast listing:

```json
[
  {
    "id": "abc-123-...",
    "title": "Discussion about memory",
    "created_at": "2025-12-09T10:00:00",
    "updated_at": "2025-12-09T12:30:00",
    "message_count": 24,
    "project_id": null,
    "user_id": "user-456-..."
  }
]
```

### Conversation File

Each conversation is a complete JSON document:

```json
{
  "id": "abc-123-...",
  "title": "Discussion about memory",
  "created_at": "2025-12-09T10:00:00",
  "updated_at": "2025-12-09T12:30:00",
  "messages": [
    {
      "role": "user",
      "content": "How does memory work?",
      "timestamp": "2025-12-09T10:00:00",
      "user_id": "user-456-..."
    },
    {
      "role": "assistant",
      "content": "Memory is hierarchical...",
      "timestamp": "2025-12-09T10:00:05",
      "input_tokens": 1500,
      "output_tokens": 200,
      "provider": "anthropic",
      "model": "claude-sonnet-4-20250514"
    }
  ],
  "last_summary_timestamp": "2025-12-09T11:00:00",
  "messages_since_last_summary": 8,
  "working_summary": "Discussed memory architecture...",
  "user_id": "user-456-..."
}
```

## ConversationManager

The `ConversationManager` class handles all conversation operations:

### Creating Conversations

```python
manager = ConversationManager("./data/conversations")

# Create new conversation
conv = manager.create_conversation(
    title="Optional title",
    project_id="project-uuid",  # Optional
    user_id="user-uuid"         # Optional
)
```

### Adding Messages

```python
manager.add_message(
    conversation_id=conv.id,
    role="user",
    content="Hello!",
    user_id="user-uuid"
)

manager.add_message(
    conversation_id=conv.id,
    role="assistant",
    content="Hey! <gesture:wave>",
    animations=[{"type": "gesture", "name": "wave"}],
    input_tokens=1500,
    output_tokens=50,
    provider="anthropic",
    model="claude-sonnet-4-20250514"
)
```

### Listing Conversations

```python
# All conversations (most recent first)
conversations = manager.list_conversations(limit=20)

# Filter by user
conversations = manager.list_conversations(user_id="user-uuid")

# Filter by project
conversations = manager.list_by_project(project_id="project-uuid")
```

### Searching

```python
# Search by title or content
results = manager.search_conversations("memory system", limit=10)
```

## Summarization Integration

Conversations track summarization state:

### Auto-Summary Trigger

```python
# Check if conversation needs summarization
if manager.needs_auto_summary(conv_id, threshold=30):
    # Trigger summarization
    unsummarized = manager.get_unsummarized_messages(conv_id)
    # ... generate summary ...
    manager.mark_messages_summarized(conv_id, last_timestamp, count)
```

### Working Summary

Each conversation can have a working summary - a compressed version of all summaries for efficient context injection:

```python
# Update working summary
manager.update_working_summary(conv_id, "Compressed summary text...")

# Retrieve for context
summary = manager.get_working_summary(conv_id)
```

### Excluding Messages

Messages can be excluded from summarization (e.g., system messages):

```python
manager.exclude_message(conv_id, message_timestamp, exclude=True)
```

## Multi-User Support

Conversations support user isolation:

- **user_id field**: Owner of the conversation
- **Filtering**: List endpoints filter by user_id
- **Shared conversations**: Conversations with `user_id=None` are visible to all

```python
# User only sees their conversations (and shared ones)
conversations = manager.list_conversations(user_id="user-123")
```

## Project Association

Conversations can belong to projects:

```python
# Assign to project
manager.assign_to_project(conv_id, project_id="project-uuid")

# Remove from project
manager.assign_to_project(conv_id, project_id=None)

# List by project
project_conversations = manager.list_by_project("project-uuid")
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/conversations` | GET | List conversations |
| `/conversations` | POST | Create conversation |
| `/conversations/{id}` | GET | Get conversation |
| `/conversations/{id}` | DELETE | Delete conversation |
| `/conversations/{id}/title` | PUT | Update title |
| `/conversations/{id}/messages` | GET | Get messages |
| `/conversations/search` | GET | Search conversations |

## WebSocket Integration

Conversations are the primary context for WebSocket chat:

```python
# Connection includes conversation_id
ws://localhost:8000/ws?conversation_id={uuid}&user_id={uuid}
```

Messages are automatically persisted during WebSocket communication.

## Title Generation

Titles are auto-generated from the first user message:

```python
def _generate_title(self, first_message: str, max_length: int = 50) -> str:
    """Take first line, truncate if needed."""
    lines = first_message.strip().split('\n')
    title = lines[0][:max_length]
    return title or "New Conversation"
```

Users can update titles via API or TUI.

## Key Files

- `backend/conversations.py` - ConversationManager class
- `backend/main_sdk.py:2500-2800` - Conversation API endpoints
- `tui-frontend/widgets/sidebar.py` - Conversation list UI
