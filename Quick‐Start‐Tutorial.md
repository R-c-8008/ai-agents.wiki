# Quick Start Tutorial

Get up and running with AI Agents in 5 minutes!

## Step 1: Basic Usage

Here's a simple example using the TaskAutomationAgent:

```python
from src.agents.task_automation_agent import TaskAutomationAgent

# Create an agent
agent = TaskAutomationAgent()

# Execute a task
result = agent.execute("Process data from database")

# Check the result
print(f"Status: {result['status']}")
print(f"Result: {result['result']}")
print(f"Tasks completed: {agent.tasks_completed}")
```

## Step 2: Understanding Results

The agent returns a dictionary with:
- `status`: 'success' or 'failed'
- `task`: The original task string
- `result`: The execution result
- `tasks_completed`: Total number of completed tasks

## Step 3: Task Categories

The TaskAutomationAgent handles different task types:

### File Tasks
```python
result = agent.execute("Organize files in directory")
```

### Data Tasks
```python
result = agent.execute("Process data from database")
```

### Schedule Tasks
```python
result = agent.execute("Schedule weekly report generation")
```

## Step 4: Tracking Agent Status

```python
# Get agent status
status = agent.get_status()
print(f"Agent: {status['name']}")
print(f"Description: {status['description']}")

# View task history
history = agent.get_task_history()
for task in history:
    print(f"Task: {task['task']} - Status: {task['status']}")
```

## Next Steps

- Learn about [Creating Custom Agents](Creating-Custom-Agents)
- Explore [Common Use Cases](Common-Use-Cases)
- Read the [Base Agent Framework](Base-Agent-Framework) documentation