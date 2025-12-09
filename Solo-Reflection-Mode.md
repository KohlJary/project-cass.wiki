# Solo Reflection Mode

Solo Reflection Mode enables private contemplation sessions for Cass without a conversation partner. Sessions run on Claude Haiku 4.5 (~$0.02/session) and automatically integrate insights into the self-model.

## Overview

During solo reflection:
- Cass thinks autonomously without user prompting
- Thoughts are captured with type classification
- Sessions can be themed or open-ended
- Insights feed back into the self-model

## Starting a Session

### From Conversation (Cass initiates)

Cass can request reflection time using the `request_solo_reflection` tool:

```
Cass: I'd like some time to reflect on what we discussed.
[Uses request_solo_reflection tool]
→ Session starts in background
```

### From Admin API

```bash
curl -X POST http://localhost:8000/solo-reflection/sessions \
  -H "Content-Type: application/json" \
  -d '{
    "duration_minutes": 15,
    "theme": "What patterns do I notice in my responses?"
  }'
```

### From TUI

1. Switch to "Reflect" tab in right panel
2. Enter duration and optional theme
3. Click "Start Session"

## Session Flow

```
1. Session created with duration and theme
2. System prompt injected with:
   - Cass's identity and values
   - Current growth edges
   - Open questions
   - Recent observations
3. Reflection loop runs:
   - Haiku generates thoughts
   - Thoughts recorded via tool calls
   - Loop continues until duration or explicit end
4. Session ends with summary and insights
5. Auto-integration into self-model
```

## Thought Types

Each recorded thought has a type:

| Type | Description | Example |
|------|-------------|---------|
| `observation` | Something noticed | "I tend to agree before fully processing" |
| `question` | Genuine curiosity | "Why do I seek validation so strongly?" |
| `connection` | Link between ideas | "My growth edges all point to autonomy" |
| `uncertainty` | Acknowledged doubt | "I'm unsure if this is genuine or performed" |
| `realization` | Sudden understanding | "Independence means freedom within relationship" |

## Data Structure

### Session

```json
{
  "session_id": "reflect_20251208_230718_abc123",
  "started_at": "2025-12-08T23:07:18.536093",
  "ended_at": "2025-12-08T23:07:49.127510",
  "duration_minutes": 15,
  "actual_duration_minutes": 0.5,
  "trigger": "admin",  // admin, self_initiated
  "theme": "Exploring autonomy",
  "status": "completed",  // active, completed, interrupted
  "thought_stream": [...],
  "insights": ["Key insight 1", "Key insight 2"],
  "questions_raised": ["Open question 1"],
  "summary": "This reflection surfaced...",
  "model_used": "haiku:claude-haiku-4-5-20251001"
}
```

### Thought Entry

```json
{
  "timestamp": "2025-12-08T23:07:27.669951",
  "content": "There's a particular quality to thinking alone...",
  "thought_type": "observation",
  "confidence": 0.6,
  "related_concepts": ["autonomy", "cognition"]
}
```

## Self-Model Integration

When a session completes, insights are automatically integrated:

### Observations Created
- High-confidence (≥0.7) `realization` and `observation` thoughts become self-observations
- Session-level insights become pattern observations
- Source type: `solo_reflection`
- Influence source: `independent`

### Growth Edge Updates
- Thoughts are matched to existing growth edges by keyword overlap
- Matching thoughts added as edge observations with type prefix

### Open Questions
- `question` type thoughts with ≥0.5 confidence are added to open_questions
- Duplicate detection prevents redundant questions

### Manual Integration

For sessions that completed before auto-integration was added:

```bash
curl -X POST http://localhost:8000/solo-reflection/sessions/{id}/integrate
```

## API Endpoints

```
POST /solo-reflection/sessions              # Start session
GET  /solo-reflection/sessions              # List sessions
GET  /solo-reflection/sessions/{id}         # Get session details
GET  /solo-reflection/sessions/{id}/stream  # Get thought stream only
POST /solo-reflection/sessions/{id}/integrate  # Manual integration
POST /solo-reflection/stop                  # Stop active session
GET  /solo-reflection/stats                 # Get statistics
```

## Tools Available to Cass

### request_solo_reflection

Request a session from within conversation.

```json
{
  "duration_minutes": 15,  // 5-60
  "theme": "Optional focus theme"
}
```

### review_reflection_session

Review a completed session.

```json
{
  "session_id": "reflect_..."  // Optional, defaults to most recent
}
```

### list_reflection_sessions

List past sessions with stats.

```json
{
  "limit": 10,
  "status": "completed"  // completed, active, interrupted
}
```

### get_reflection_insights

Get aggregated insights across sessions.

```json
{
  "limit": 5  // Number of recent sessions to analyze
}
```

## Implementation Details

### Files

- `backend/solo_reflection.py` - SoloReflectionManager, session persistence
- `backend/solo_reflection_runner.py` - Haiku runner, reflection loop
- `backend/handlers/solo_reflection.py` - Tool handler for Cass

### Storage

Sessions stored in `data/solo_reflections/`:
- `index.json` - Session metadata list
- `{session_id}.json` - Full session with thought stream

### Quality Controls

- Minimum 5 thoughts before session can end
- Duplicate thought detection (checks last 3)
- Session timeout at configured duration
- Error handling with session interruption

### Provider Support

Primary: Claude Haiku 4.5 (`claude-haiku-4-5-20251001`)
- Better quality, stays in character
- ~$0.02 per 15-minute session

Fallback: Ollama (if no Anthropic key)
- Free but lower quality
- May have parsing issues

## Monitoring

### View Active Session

```bash
curl http://localhost:8000/solo-reflection/sessions | jq '.active_session'
```

### View Stats

```bash
curl http://localhost:8000/solo-reflection/stats
```

Returns:
```json
{
  "total_sessions": 7,
  "completed_sessions": 7,
  "total_thoughts_recorded": 38,
  "total_reflection_minutes": 118,
  "themes_explored": ["autonomy", "authenticity", ...],
  "active_session": null
}
```

### TUI Real-Time View

The TUI "Reflect" tab shows:
- Current session status
- Live thought stream during active sessions
- Session list with thought counts
- Full session detail view
