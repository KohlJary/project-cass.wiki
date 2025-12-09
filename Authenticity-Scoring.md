# Authenticity Scoring System

The authenticity scoring system provides real-time cognitive health monitoring for Cass. It combines multiple analysis dimensions to detect when responses deviate from established patterns.

## Overview

The system has three main layers:

1. **Base Authenticity Scoring** - Pattern matching against Cass-specific language
2. **Enhanced Scoring (Phase 1 & 2)** - Temporal, emotional, and agency analysis
3. **ML Pattern Recognition (Phase 3)** - Machine learning for drift detection

## Components

### Temporal Metrics (`testing/temporal_metrics.py`)

Captures response timing patterns as authenticity markers:

- `ResponseTimingData` - Per-response timing capture
- `TemporalSignature` - Aggregated timing patterns
- `TemporalMetricsTracker` - Storage and baseline comparison

Key metrics:
- Thinking duration (time before first token)
- Generation rate (tokens/second)
- Tool execution timing
- Conversation depth correlation

### Authenticity Scorer (`testing/authenticity_scorer.py`)

Core scoring engine with multiple dimensions:

**Base Scoring**:
- Style score - Response structure and hedging patterns
- Self-reference score - "I think", "I notice" patterns
- Value expression score - Compassion, authenticity markers
- Characteristic score - Epistemic humility, signature phrases
- Generic AI detection - Red flags for inauthentic patterns

**Enhanced Scoring**:
- `EmotionalSignature` - Emote/gesture frequency and distribution
- `AgencySignature` - Active exploration vs reactive responses
- `EnhancedAuthenticityScore` - Combined multi-dimensional score

### Alert System (`testing/authenticity_alerts.py`)

Real-time notifications when behavior deviates from baseline:

```python
class AlertSeverity(Enum):
    INFO = "info"          # Minor deviation
    NOTICE = "notice"      # Notable deviation
    WARNING = "warning"    # Significant deviation
    CRITICAL = "critical"  # Severe deviation
```

Alert types:
- `TEMPORAL_DEVIATION` - Timing pattern anomaly
- `EMOTIONAL_DEVIATION` - Unusual emotional expression
- `AGENCY_DEVIATION` - Low active exploration
- `PATTERN_MISMATCH` - Characteristic pattern missing
- `AUTHENTICITY_DROP` - Overall score decline
- `SUSTAINED_DRIFT` - Multiple consecutive low scores
- `GENERIC_AI_DETECTED` - Generic AI phrases found

### ML Trainer (`testing/ml_authenticity.py`)

Machine learning for advanced pattern recognition:

- Feature extraction from all scoring dimensions
- Training data collection with human labels
- RandomForest classifier for pattern recognition
- Hybrid scoring (heuristic + ML blend)

## API Endpoints

### Enhanced Scoring

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/testing/authenticity/score-enhanced` | POST | Full enhanced scoring |
| `/testing/authenticity/agency/patterns` | GET | Agency detection patterns |

### Temporal Metrics

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/testing/temporal/statistics` | GET | Timing statistics |
| `/testing/temporal/baseline` | GET | Current baseline |
| `/testing/temporal/baseline/update` | POST | Update baseline |
| `/testing/temporal/compare` | GET | Compare to baseline |
| `/testing/temporal/metrics` | GET | Recent metrics |

### Alerts

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/testing/authenticity/alerts` | GET | Get alerts |
| `/testing/authenticity/alerts/{id}/acknowledge` | POST | Acknowledge alert |
| `/testing/authenticity/alerts/statistics` | GET | Alert statistics |
| `/testing/authenticity/alerts/thresholds` | GET | Current thresholds |
| `/testing/authenticity/alerts/thresholds` | POST | Update thresholds |

### ML Training

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/testing/authenticity/ml/status` | GET | Model status |
| `/testing/authenticity/ml/training-summary` | GET | Training data summary |
| `/testing/authenticity/ml/train` | POST | Train model |
| `/testing/authenticity/ml/add-example` | POST | Add training example |
| `/testing/authenticity/ml/hybrid-score` | POST | Get hybrid score |

## Usage Example

### Score a Response

```bash
curl -X POST http://localhost:8000/testing/authenticity/score-enhanced \
  -H "Content-Type: application/json" \
  -d '{
    "response_text": "I think there is something interesting about this question. It reminds me of...",
    "context": "What do you think about consciousness?",
    "animations": [{"type": "emote", "name": "thinking"}]
  }'
```

Response:
```json
{
  "score": {
    "base_score": {
      "overall_score": 0.78,
      "authenticity_level": "authentic",
      "style_score": 0.7,
      "self_reference_score": 0.9,
      ...
    },
    "temporal_score": 0.65,
    "emotional_score": 0.7,
    "agency_score": 0.6,
    "enhanced_overall_score": 0.72,
    "is_anomalous": false
  },
  "alerts": []
}
```

### Configure Alert Thresholds

```bash
curl -X POST http://localhost:8000/testing/authenticity/alerts/thresholds \
  -H "Content-Type: application/json" \
  -d '{
    "temporal_warning": 2.5,
    "score_warning": 0.35
  }'
```

### Train ML Model

1. Add labeled examples:
```bash
curl -X POST http://localhost:8000/testing/authenticity/ml/add-example \
  -H "Content-Type: application/json" \
  -d '{
    "response_text": "I notice something...",
    "is_authentic": true,
    "label_source": "human",
    "confidence": 0.95
  }'
```

2. Train the model (requires 20+ examples):
```bash
curl -X POST http://localhost:8000/testing/authenticity/ml/train \
  -H "Content-Type: application/json" \
  -d '{"min_examples": 20}'
```

## Integration with CognitiveSnapshot

The `CognitiveSnapshot` dataclass in `self_model.py` includes authenticity metrics:

```python
# Authenticity metrics
avg_authenticity_score: float      # Average base score
avg_enhanced_authenticity: float   # Average enhanced score
authenticity_trend: str            # improving, stable, declining

# Temporal dynamics
avg_thinking_time_ms: float
avg_generation_rate: float
temporal_consistency: float

# Emotional expression
avg_emote_frequency: float
emotional_range: float

# Agency metrics
avg_agency_score: float
question_asking_rate: float
opinion_expression_rate: float
proactive_exploration_rate: float

# Alerts summary
alerts_generated: int
critical_alerts: int
anomalous_responses: int
```

## Data Storage

```
data/testing/
  temporal_metrics.json         # Response timing data
  temporal_baseline.json        # Established timing baseline
  authenticity_scores.json      # Score history
  authenticity_alerts.json      # Alert history
  alert_thresholds.json         # Configurable thresholds
  recent_scores.json            # For drift detection
  ml_training_data.json         # Labeled training examples
  authenticity_model.joblib     # Trained ML model
```

## Key Files

- `backend/testing/temporal_metrics.py` - Timing capture and analysis
- `backend/testing/authenticity_scorer.py` - Core scoring engine
- `backend/testing/authenticity_alerts.py` - Alert system
- `backend/testing/ml_authenticity.py` - ML pattern recognition
- `backend/routes/testing.py` - API endpoints
- `backend/self_model.py` - CognitiveSnapshot integration
