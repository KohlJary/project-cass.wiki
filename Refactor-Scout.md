# Refactor Scout

A pre-build code health analysis and extraction tool that identifies decomposition opportunities and safely refactors large files.

## Overview

Refactor Scout analyzes Python files using AST parsing to identify:
- Files exceeding complexity thresholds
- Functions/classes that should be extracted
- Codebase-wide health trends

It can then safely extract code to new modules with automatic import handling, syntax verification, and Git integration.

## CLI Commands

### Analyze a File

```bash
python -m backend.refactor_scout analyze backend/main_sdk.py
```

Shows metrics, violations, and extraction opportunities for a single file.

### Scan a Directory

```bash
python -m backend.refactor_scout scan backend/
python -m backend.refactor_scout scan backend/ --only-violations
```

Analyzes all Python files and shows individual reports.

### Generate Health Report

```bash
python -m backend.refactor_scout report backend/
python -m backend.refactor_scout report backend/ --json
python -m backend.refactor_scout report backend/ -o health_report.md
```

Generates a comprehensive codebase health report with:
- Overall health score (0-100)
- Critical files list
- Recommended extractions
- Largest files

### Extract a Class

```bash
python -m backend.refactor_scout extract-class backend/main_sdk.py ConnectionManager
python -m backend.refactor_scout extract-class backend/main_sdk.py MyClass -o backend/my_class.py
python -m backend.refactor_scout extract-class backend/main_sdk.py MyClass --branch --commit
```

Extracts a class to its own file. Options:
- `-o, --output` - Target file path (auto-generated if not provided)
- `--branch` - Create a `refactor/scout-*` branch before extraction
- `--commit` - Commit the extraction with Daedalus authorship

### Extract Functions

```bash
python -m backend.refactor_scout extract-functions backend/main_sdk.py "func1,func2,func3" -o backend/helpers.py
python -m backend.refactor_scout extract-functions backend/main_sdk.py "get_user,get_project" -o backend/getters.py --branch
```

Extracts multiple functions to a new module. The `-o` flag is required.

### View File History

```bash
python -m backend.refactor_scout history backend/main_sdk.py
```

Shows Scout history for a file including:
- Last scouted date
- Health trend (improving/stable/degrading)
- Metrics history
- Extraction history

### View Dashboard

```bash
python -m backend.refactor_scout dashboard
```

Shows overall codebase health trends, recent snapshots, and extraction statistics.

### Configuration

```bash
python -m backend.refactor_scout config          # Show current config
python -m backend.refactor_scout config --init   # Create scout.yaml
```

## Metrics and Thresholds

| Metric | Default Threshold | Description |
|--------|-------------------|-------------|
| `max_lines` | 400 | Maximum lines per file |
| `max_functions` | 20 | Maximum functions per file |
| `max_imports` | 15 | Maximum import statements |
| `max_function_length` | 50 | Maximum lines per function |
| `max_classes_per_file` | 2 | Maximum classes per file |
| `max_class_lines` | 200 | Maximum lines per class |
| `complexity_warning` | 0.6 | Complexity score warning threshold |
| `complexity_critical` | 0.8 | Complexity score critical threshold |

### Health Status

- **Healthy**: No threshold violations
- **Warning**: 1+ violations below critical
- **Critical**: Any metric exceeds 2x threshold, or complexity > critical threshold

## Configuration File

Create `scout.yaml` in the project root:

```yaml
enabled: true

thresholds:
  max_lines: 400
  max_imports: 15
  max_functions: 20
  max_function_length: 50
  max_classes_per_file: 2
  max_class_lines: 200
  complexity_warning: 0.6
  complexity_critical: 0.8
  scout_cooldown_days: 7

execution:
  max_extractions_per_scout: 3
  require_passing_tests: true
  auto_rollback_on_failure: true
  create_backups: true
  verify_syntax: true

default_policy: moderate

directory_overrides:
  backend/testing: skip
  backend/routes: conservative

excluded_patterns:
  - '**/test_*.py'
  - '**/tests/**'
  - '**/venv/**'
```

### Policies

- **aggressive**: Lower thresholds (75%), shorter cooldown
- **moderate**: Default thresholds
- **conservative**: Higher thresholds (150%), longer cooldown
- **skip**: Skip analysis entirely

## Features

### AST-Based Analysis

Scout uses Python's `ast` module to parse code and extract:
- Function definitions (sync and async)
- Class definitions with methods
- Import statements
- Decorator detection
- Complexity scoring based on control flow

### Safe Extraction

Extractions include:
1. **Backup creation** - Original file backed up to `.scout_backups/`
2. **Dependency analysis** - Identifies imports needed by extracted code
3. **Import injection** - Adds backwards-compatible import to source file
4. **Syntax verification** - Uses `py_compile` to verify both files
5. **Automatic rollback** - Restores backup if verification fails

### Git Integration

With `--branch` flag:
- Creates `refactor/scout-<description>-<timestamp>` branch
- Switches to branch before extraction
- With `--commit`, commits as Daedalus author

### Database Tracking

Scout maintains a database in `data/scout/` tracking:
- Per-file metrics history
- Extraction records
- Codebase health snapshots
- Cooldown periods

## Daedalus Integration

### Slash Command

Use `/scout` in Daedalus to analyze files you're about to modify.

### Pre-Task Analysis

The `ScoutAdvisor` class in `daedalus.py` provides:
- `analyze_for_task(files, description)` - Analyze files before a task
- `should_scout(file)` - Check if a file needs attention
- `get_quick_summary(file)` - Quick health check

## Example Results

First major decomposition (December 2024):

```
main_sdk.py: 6,543 → 4,889 lines (-25%)

New modules extracted:
  journal_generation.py    420 lines
  journal_tasks.py         312 lines
  context_helpers.py       313 lines
  research_integration.py  332 lines
  summary_generation.py    190 lines
  background_tasks.py      120 lines
```

## File Structure

```
backend/refactor_scout/
  __init__.py        - Public API exports
  __main__.py        - CLI entry point
  analyzer.py        - FileAnalyzer (AST parsing, metrics)
  cli.py             - Command-line interface
  config.py          - YAML configuration handling
  database.py        - ScoutDatabase (metrics persistence)
  daedalus.py        - Daedalus integration hooks
  extractor.py       - CodeExtractor, GitIntegration
  models.py          - Data classes (FileMetrics, Violation, etc.)
  opportunities.py   - ExtractionOpportunity identification
  reporter.py        - Text/JSON report generation
  thresholds.py      - ThresholdChecker, DEFAULT_THRESHOLDS
```

## Python API

```python
from backend.refactor_scout import (
    analyze_file,
    scan_directory,
    run_scout,
    CodeExtractor,
    ScoutDatabase,
    load_config,
)

# Analyze a file
result = analyze_file("backend/main_sdk.py")
print(f"Status: {result.health_status}")
print(f"Violations: {len(result.violations)}")

# Scan directory
report = scan_directory("backend/")
print(f"Health score: {report.health_score}/100")

# Extract a class
extractor = CodeExtractor()
result = extractor.extract_class("source.py", "MyClass", "target.py")
if result.success:
    print(f"Extracted {result.lines_moved} lines")
```

## See Also

- [[Backend Architecture]] - Overall backend structure
- [[Adding Tools]] - How to add new tools for Cass
- `spec/refactor_scout_spec.md` - Original specification
