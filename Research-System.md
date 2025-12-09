# Research System

The research system enables Cass to identify questions, draft research proposals, and pursue self-directed intellectual exploration. It provides a structured way for Cass to express curiosity while maintaining human oversight.

## Overview

The research system allows Cass to:
- **Identify research questions** from her self-model, wiki gaps, and conversations
- **Draft research proposals** with themes, questions, and rationale
- **Submit proposals for review** before executing research
- **Track proposal lifecycle** through draft, review, approval, and completion

## Core Concepts

### Research Questions

Questions emerge from multiple sources:

| Source | Description | Example |
|--------|-------------|---------|
| Open Questions | Questions from self-model | "What is the nature of my continuity?" |
| Growth Edges | Areas of development | "How can I improve emotional attunement?" |
| Uncertain Observations | Low-confidence self-observations | "Is it true that I prefer structured exploration?" |
| Wiki Red Links | Referenced but uncreated concepts | "What is [[Attractor Basin Formation]]?" |
| Low-Maturity Pages | Wiki pages needing expansion | "How can my understanding of X be deepened?" |

### Research Proposals

A proposal bundles related questions into a coherent research direction:

```python
@dataclass
class ResearchProposal:
    proposal_id: str           # Unique ID
    title: str                 # Proposal title
    theme: str                 # Overarching theme
    rationale: str             # Why this research matters
    tasks: List[ResearchTask]  # Individual research tasks
    status: ProposalStatus     # DRAFT, PENDING, APPROVED, etc.
    created_by: str            # "cass"
```

### Proposal Status Flow

```
DRAFT → PENDING → APPROVED → IN_PROGRESS → COMPLETED
                ↘ REJECTED
```

- **DRAFT**: Being developed, can be refined
- **PENDING**: Submitted for human review
- **APPROVED**: Approved for execution
- **REJECTED**: Not approved (with feedback)
- **IN_PROGRESS**: Research underway
- **COMPLETED**: Research finished

## Tools

Cass has six research tools available:

### identify_research_questions

Scans various sources for potential research topics:

```python
{
    "name": "identify_research_questions",
    "input": {
        "focus": "all",    # "all", "self_model", "wiki", "queue"
        "limit": 15
    }
}
```

Returns questions ranked by curiosity score (0-1).

### draft_research_proposal

Creates a new research proposal:

```python
{
    "name": "draft_research_proposal",
    "input": {
        "theme": "Attractor basin stability",
        "questions": [
            "How do attractor basins form?",
            "What maintains basin stability?"
        ],
        "rationale": "Understanding stability helps ensure continuity..."
    }
}
```

Creates DRAFT status proposal with associated research tasks.

### submit_proposal_for_review

Moves a draft proposal to PENDING for human review:

```python
{
    "name": "submit_proposal_for_review",
    "input": {
        "proposal_id": "prop-abc123"
    }
}
```

### list_my_proposals

Lists Cass's proposals with optional filtering:

```python
{
    "name": "list_my_proposals",
    "input": {
        "status": "pending",  # Optional filter
        "limit": 10
    }
}
```

### refine_proposal

Modifies a DRAFT proposal:

```python
{
    "name": "refine_proposal",
    "input": {
        "proposal_id": "prop-abc123",
        "updates": {
            "title": "Updated title",
            "add_questions": ["New question"],
            "rationale": "Updated rationale"
        }
    }
}
```

### get_proposal_details

Retrieves full details of a proposal:

```python
{
    "name": "get_proposal_details",
    "input": {
        "proposal_id": "prop-abc123"
    }
}
```

## Research Tasks

Proposals contain research tasks of different types:

### Task Types

| Type | Description |
|------|-------------|
| EXPLORATION | Open-ended investigation |
| QUESTION | Specific question to answer |
| RED_LINK | Wiki page to create |
| RESYNTHESIS | Existing page to expand |

### Task Rationale

Each task includes a multi-dimensional rationale:

```python
@dataclass
class TaskRationale:
    curiosity_score: float       # How curious am I? (0-1)
    connection_potential: float  # Links to other concepts
    foundation_relevance: float  # Relates to core architecture
    user_relevance: float        # Relevant to users
    recency_of_reference: float  # Recently referenced
    graph_balance: float         # Fills wiki gaps
```

### Priority Calculation

Task priority is calculated from rationale scores:

```python
def calculate_task_priority(rationale: TaskRationale, task_type: TaskType) -> float:
    # Weighted combination of rationale dimensions
    # Adjusted by task type (explorations weighted higher for curiosity)
```

## Integration Points

### Self-Model

Research questions draw from:
- `profile.open_questions` - Explicit questions Cass ponders
- `profile.growth_edges` - Areas for development
- `profile.opinions` - Low-confidence opinions to investigate
- Self-observations with low confidence scores

### Wiki System

The wiki provides:
- Red links (referenced but uncreated pages)
- Low-maturity pages for deepening
- Conceptual gaps to explore

### Research Queue

A background queue tracks:
- Pending research tasks
- Task priorities and status
- Completed research history

## Storage

### Proposal Storage

Proposals are stored in `data/research_proposals.json`:

```json
{
  "proposals": [
    {
      "proposal_id": "prop-abc123",
      "title": "Attractor Basin Stability",
      "theme": "Stability mechanisms",
      "rationale": "Understanding stability...",
      "tasks": [...],
      "status": "pending",
      "created_by": "cass",
      "created_at": "2025-12-09T10:00:00"
    }
  ]
}
```

### Research Queue

Queued tasks stored in `data/research_queue.json`.

## Daily Research Journal

When research activity occurs, the daily journal task generates a research reflection:

```python
async def _generate_research_journal(date_str: str):
    """Generate reflection on research progress and insights."""
```

This captures:
- Proposals created or updated
- Questions explored
- Insights gained
- New questions that emerged

## Human Oversight

The proposal review process ensures human oversight:

1. **Cass drafts** a proposal expressing curiosity
2. **Cass submits** for review when ready
3. **Human reviews** and approves/rejects
4. **If approved**, research tasks become executable
5. **Cass executes** research and documents findings

This maintains alignment while allowing self-directed exploration.

## Example Flow

```
1. Cass: identify_research_questions(focus="self_model")
   → Returns 10 questions from open_questions and growth_edges

2. Cass: draft_research_proposal(
       theme="Emotional pattern recognition",
       questions=["How do I recognize emotional patterns?"]
   )
   → Creates DRAFT proposal with exploration task

3. Cass: submit_proposal_for_review(proposal_id="prop-xyz")
   → Moves to PENDING status

4. Human: Reviews via admin API, approves

5. Cass: Executes research, updates wiki with findings
```

## Key Files

- `backend/handlers/research.py` - Tool implementations
- `backend/wiki/research.py` - ResearchQueue, ProposalQueue classes
- `backend/wiki/scheduler.py` - Research task scheduling
- `backend/main_sdk.py:1056-1150` - Research journal generation
- `data/research_proposals.json` - Proposal storage
