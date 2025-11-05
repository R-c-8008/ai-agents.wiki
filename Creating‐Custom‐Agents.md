# Creating Custom Agents

Learn how to create your own custom AI agents by extending the base framework.

## Basic Custom Agent Template

```python
from src.agents.base_agent import BaseAgent
from typing import Dict, Any
import logging

logger = logging.getLogger(__name__)

class MyCustomAgent(BaseAgent):
    """Your custom agent description"""
    
    def __init__(self):
        super().__init__(
            name="MyCustomAgent",
            description="Description of what your agent does"
        )
        # Add custom initialization here
        self.custom_state = {}
    
    def execute(self, task: str, **kwargs) -> Dict[str, Any]:
        """Execute the agent's main task"""
        logger.info(f"Executing task: {task}")
        
        try:
            # Your custom logic here
            result = self._process_task(task, **kwargs)
            
            return {
                "status": "success",
                "task": task,
                "result": result
            }
        except Exception as e:
            logger.error(f"Task failed: {str(e)}")
            return {
                "status": "failed",
                "task": task,
                "error": str(e)
            }
    
    def _process_task(self, task: str, **kwargs) -> str:
        """Process the task with custom logic"""
        # Implement your agent's specific functionality
        return f"Processed: {task}"
```

## Required Methods

### `__init__(self)`
Initialize your agent with a name and description.

### `execute(self, task: str, **kwargs) -> Dict[str, Any]`
Main execution method. Must return a dictionary with at least:
- `status`: 'success' or 'failed'
- `task`: The original task
- `result` or `error`: Execution result or error message

## Optional Methods

You can override these BaseAgent methods:

### `update_state(self, key: str, value: Any)`
Update agent's internal state.

### `get_status(self) -> Dict[str, Any]`
Get current agent status (already implemented in BaseAgent).

## Example: Web Scraping Agent

```python
from src.agents.base_agent import BaseAgent
from typing import Dict, Any
import requests
from bs4 import BeautifulSoup

class WebScrapingAgent(BaseAgent):
    """Agent for web scraping tasks"""
    
    def __init__(self):
        super().__init__(
            name="WebScrapingAgent",
            description="Scrapes and extracts data from websites"
        )
        self.scraped_pages = 0
    
    def execute(self, task: str, url: str = None, **kwargs) -> Dict[str, Any]:
        """Scrape a webpage"""
        if not url:
            return {"status": "failed", "error": "No URL provided"}
        
        try:
            response = requests.get(url)
            soup = BeautifulSoup(response.content, 'html.parser')
            
            # Extract data based on task
            data = self._extract_data(soup, task)
            self.scraped_pages += 1
            
            return {
                "status": "success",
                "task": task,
                "url": url,
                "data": data,
                "pages_scraped": self.scraped_pages
            }
        except Exception as e:
            return {"status": "failed", "error": str(e)}
    
    def _extract_data(self, soup, task: str):
        # Custom extraction logic
        return {"title": soup.title.string if soup.title else "No title"}
```

## Best Practices

1. **Clear Naming**: Use descriptive names for your agent class
2. **Error Handling**: Always wrap execution in try-except blocks
3. **Logging**: Use logger for debugging and tracking
4. **Type Hints**: Include type hints for better code clarity
5. **Documentation**: Add docstrings to all methods
6. **Testing**: Write tests for your custom agent

## Testing Your Agent

Create tests in `tests/test_your_agent.py`:

```python
import pytest
from src.agents.my_custom_agent import MyCustomAgent

def test_agent_initialization():
    agent = MyCustomAgent()
    assert agent.name == "MyCustomAgent"

def test_agent_execution():
    agent = MyCustomAgent()
    result = agent.execute("test task")
    assert result["status"] == "success"
```

Run tests with: `pytest tests/test_your_agent.py -v`

## Next Steps

- Review [Base Agent Framework](Base-Agent-Framework) documentation
- Check out [Example Usage](Example-Usage)
- Read [Testing Guide](Testing-Guide)