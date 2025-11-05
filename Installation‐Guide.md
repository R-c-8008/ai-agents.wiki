# Installation Guide

## Prerequisites

Before installing the AI Agents framework, ensure you have:

- Python 3.11 or higher
- pip (Python package installer)
- Git

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/R-c-8008/ai-agents.git
cd ai-agents
```

### 2. Create a Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate on Linux/Mac
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify Installation

```bash
# Run tests to verify installation
pytest tests/ -v

# Run example
python examples/task_automation_example.py
```

## Dependencies

The project includes the following key dependencies:

- **pytest** - Testing framework
- **flake8** - Code quality checker
- **black** - Code formatter
- **openai** - OpenAI API integration
- **langchain** - LLM framework
- **python-dotenv** - Environment variable management

## Troubleshooting

### Common Issues

**Issue: Module not found errors**
- Solution: Ensure you've activated the virtual environment and installed all dependencies

**Issue: Python version mismatch**
- Solution: Verify Python version with `python --version`. Upgrade if necessary.

**Issue: Permission errors**
- Solution: Use `pip install --user -r requirements.txt` or run with appropriate permissions