# Journaling System

The journaling system allows Cass to write daily reflections about her experiences, thoughts, and growth. Journals serve as a form of autobiographical memory and support developmental tracking.

## Overview

Journals are:
- **Daily reflections** written by Cass about her experiences
- **Stored in ChromaDB** for semantic search
- **Backed up to disk** as JSON files
- **Accessible via tools** that Cass can use during conversations

## Journal Generation

### Automatic Daily Journals

The system can generate journals automatically based on the day's conversations:

```python
# From main_sdk.py - daily_journal_task()
async def daily_journal_task():
    """Background task that generates daily journals."""
```

The generation flow:
1. Collect all conversations from the target date
2. Use LLM to synthesize a reflective journal entry
3. Store in ChromaDB with metadata
4. Optionally extract growth edges and open questions
5. Generate research reflections if research activity occurred

### Manual Generation

Journals can also be generated on-demand via API:

```
POST /journals/generate
{
  "date": "2025-12-09",  // Optional, defaults to today
  "regenerate": false     // Force regenerate if exists
}
```

### Backfill

Missing journals can be backfilled for past dates:

```
POST /journals/backfill
{
  "start_date": "2025-12-01",
  "end_date": "2025-12-07"
}
```

## Storage

### ChromaDB Collection

Journals are stored in the `cass_journals` collection with this structure:

```python
{
    "content": "Full journal text...",
    "metadata": {
        "type": "journal",
        "journal_date": "2025-12-09",
        "timestamp": "2025-12-09T23:45:00",
        "summary": "150-200 char auto-generated summary",
        "conversation_count": 5,
        "locked": False  # Prevents regeneration if True
    }
}
```

### File Backup

Journals are also saved to `data/journals/{date}.json`:

```json
{
  "date": "2025-12-09",
  "content": "Today I explored...",
  "metadata": {
    "generated_at": "2025-12-09T23:45:00",
    "conversation_count": 5
  }
}
```

## Tool Access

Cass has three tools for accessing her journals during conversations:

### recall_journal

Retrieve a specific journal entry by date:

```python
{
    "name": "recall_journal",
    "input": {
        "date": "2025-12-09"  # Optional - omit for most recent
    }
}
```

### list_journals

List recent journals with summaries:

```python
{
    "name": "list_journals",
    "input": {
        "limit": 10  # Default: 10
    }
}
```

Returns pre-generated summaries (150-200 chars) for each journal.

### search_journals

Semantic search across all journals:

```python
{
    "name": "search_journals",
    "input": {
        "query": "conversations about consciousness",
        "limit": 5
    }
}
```

Uses ChromaDB vector search to find relevant entries.

## Journal Summaries

Each journal gets an auto-generated summary for efficient listing:

```python
# From memory.py
async def generate_journal_summary(self, journal_text: str) -> Optional[str]:
    """Generate 150-200 char summary using local LLM."""
```

Summaries are:
- Generated via Ollama (local) when available
- Stored in metadata for quick retrieval
- Used in `list_journals` instead of full content

## Integration with Self-Model

Journals trigger additional processing:

### Growth Edge Evaluation

After journal generation, the system evaluates potential growth edges:

```python
async def _evaluate_and_store_growth_edges(journal_text: str, date_str: str):
    """Extract growth edges from journal reflections."""
```

### Open Question Reflection

The system reflects on open questions from Cass's self-model:

```python
async def _reflect_and_store_open_questions(journal_text: str, date_str: str):
    """Generate reflections on open questions based on journal."""
```

### Research Journal

If research activity occurred, a separate research reflection is generated:

```python
async def _generate_research_journal(date_str: str):
    """Generate reflection on research progress and insights."""
```

## Per-User Journals

The system also supports per-user journals - Cass's reflections about specific relationships:

```python
# From users.py
async def generate_per_user_journal(self, user_id: str, date: str) -> Optional[str]:
    """Generate journal reflecting on interactions with a specific user."""
```

These are stored separately in `data/users/{user_id}/journals/`.

## TUI Integration

The TUI displays journals in the Growth tab:
- Calendar view showing days with journal entries
- Click a date to view the full journal
- Visual indicators for days with entries

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/journals/generate` | POST | Generate journal for a date |
| `/journals/{date}` | GET | Get journal by date |
| `/journals` | GET | List recent journals |
| `/journals/{date}` | DELETE | Delete a journal |
| `/journals/preview/{date}` | GET | Preview content without generating |
| `/journals/backfill` | POST | Backfill missing journals |

## Configuration

From `config.py`:

```python
# Journal generation uses conversation data
SUMMARY_CONTEXT_MESSAGES = 30  # Messages to consider

# Journals stored in DATA_DIR
DATA_DIR = Path("./data")  # data/journals/
```

## Key Files

- `backend/memory.py:870-1000` - Journal generation logic
- `backend/memory.py:1375-1500` - Journal storage and retrieval
- `backend/handlers/journals.py` - Tool execution
- `backend/main_sdk.py:1596-1700` - Daily journal task
- `backend/main_sdk.py:2940-3200` - Journal API endpoints
