# CLAUDE.md - AI Assistant Guide for Agency Swarm

This document provides comprehensive guidance for AI assistants working with the Agency Swarm codebase. It covers the repository structure, development workflows, coding conventions, and key patterns to follow when modifying or extending this framework.

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Key Concepts](#key-concepts)
- [Development Workflows](#development-workflows)
- [Coding Conventions](#coding-conventions)
- [Common Tasks](#common-tasks)
- [Testing](#testing)
- [Contributing](#contributing)
- [Important Notes](#important-notes)

---

## Project Overview

**Agency Swarm** is an open-source agent orchestration framework built on top of OpenAI's Assistants API. It enables the creation of collaborative swarms of AI agents (Agencies), each with distinct roles and capabilities. The framework emphasizes:

- **Production-ready code**: No placeholders or hypothetical examples
- **Customizable agent roles**: Full control over agent behaviors and prompts
- **Tool-based capabilities**: Pydantic-based tools with automatic validation
- **Efficient agent communication**: Directional communication flows between agents
- **State management**: Persistent agent state via `settings.json`
- **Self-improvement**: Genesis Agency can create other agencies autonomously

### Key Technologies

- **Python**: 3.7+
- **OpenAI API**: 1.51.2 (Assistants API)
- **Pydantic**: 2.8.2 (data validation)
- **Package Management**: setuptools with setuptools_scm for versioning
- **Documentation**: MkDocs with Material theme
- **Testing**: Python unittest

### Project Links

- **Documentation**: https://vrsen.github.io/agency-swarm/
- **GitHub**: https://github.com/VRSEN/agency-swarm
- **Discord**: https://discord.gg/cw2xBaWfFM

---

## Repository Structure

```
AI-agents-healthcare/
├── agency_swarm/              # Main package (86 Python files)
│   ├── __init__.py           # Package initialization, exports main classes
│   ├── cli.py                # Command-line interface entry point
│   │
│   ├── agency/               # Core Agency orchestration
│   │   ├── agency.py         # Main Agency class (orchestrates multi-agent systems)
│   │   └── genesis/          # Self-improving agency system
│   │       ├── GenesisCEO/   # Orchestrates agency creation
│   │       ├── AgentCreator/ # Creates new agents from descriptions
│   │       ├── ToolCreator/  # Generates tools from requirements
│   │       └── OpenAPICreator/ # Converts OpenAPI specs to tools
│   │
│   ├── agents/               # Agent implementations
│   │   ├── agent.py          # Base Agent class (wraps OpenAI Assistants)
│   │   ├── Devid/            # Pre-built software developer agent
│   │   │   ├── Devid.py
│   │   │   ├── instructions.md
│   │   │   └── tools/        # Developer-specific tools
│   │   └── BrowsingAgent/    # Pre-built web browsing agent
│   │       ├── BrowsingAgent.py
│   │       ├── instructions.md
│   │       ├── requirements.txt
│   │       └── tools/        # Browser automation tools
│   │
│   ├── tools/                # Tool infrastructure
│   │   ├── BaseTool.py       # Abstract base class for all tools
│   │   ├── ToolFactory.py    # Tool creation utilities
│   │   └── oai/              # OpenAI-specific tools (FileSearch, CodeInterpreter)
│   │
│   ├── threads/              # Thread/conversation management
│   │   ├── thread.py         # Synchronous thread management
│   │   └── thread_async.py   # Async thread implementation
│   │
│   ├── messages/             # Message formatting
│   │   └── message_output.py # Message output formatting
│   │
│   ├── user/                 # User interaction
│   │   └── user.py           # User interface management
│   │
│   └── util/                 # Utilities and helpers
│       ├── oai.py            # OpenAI client management (singleton)
│       ├── streaming.py      # AgencyEventHandler for streaming
│       ├── shared_state.py   # Shared state between tools
│       ├── validators.py     # LLM-based validation
│       ├── cli/              # CLI utilities
│       └── helpers/          # Helper functions
│
├── docs/                     # MkDocs documentation
│   ├── index.md
│   ├── quick_start.md
│   ├── api.md
│   ├── advanced-usage/
│   └── introduction/
│
├── tests/                    # Unit tests
│   ├── test_agency.py
│   ├── test_tool_factory.py
│   ├── data/                 # Test data
│   └── demos/                # Demo scripts
│
├── notebooks/                # Jupyter notebooks (examples)
│
├── .github/workflows/        # CI/CD workflows
│   ├── test.yml             # Run tests
│   ├── docs.yml             # Build documentation
│   ├── publish.yml          # Publish to PyPI
│   └── close-issues.yml     # Automated issue management
│
├── pyproject.toml           # Modern Python packaging config
├── setup.py                 # Legacy packaging (still used)
├── mkdocs.yml               # Documentation configuration
├── requirements.txt         # Core dependencies
├── .cursorrules             # AI assistant instructions
├── .gitignore
├── LICENSE                  # MIT License
├── README.md
├── CONTRIBUTING.md
└── CLAUDE.md               # This file
```

---

## Key Concepts

### 1. Agents

**Agents** are autonomous entities with specific roles and capabilities. Each agent:

- Has a unique name, description, and instructions
- Can use specific tools to perform tasks
- Communicates with other agents via SendMessage tool
- Persists its state in `settings.json`
- Is backed by an OpenAI Assistant

**Agent Structure:**

```python
from agency_swarm import Agent

class CEO(Agent):
    def __init__(self):
        super().__init__(
            name="CEO",
            description="Responsible for client communication, task planning and management.",
            instructions="./instructions.md",  # Path to markdown instructions
            tools=[MyCustomTool],               # List of tool classes (not instances)
            tools_folder="./tools",             # Auto-import tools from folder
            files_folder="./files",             # Files to upload to OpenAI
            schemas_folder="./schemas",         # OpenAPI schemas → tools
            temperature=0.5,
            max_prompt_tokens=25000,
            model="gpt-4o"                      # OpenAI model to use
        )
```

### 2. Tools

**Tools** are specific actions that agents can perform. They:

- Extend `BaseTool` from `agency_swarm.tools`
- Use Pydantic for field validation
- Auto-generate OpenAI function schemas
- Must implement a `run()` method that returns a string
- Can access shared state across agents

**Tool Structure:**

```python
from agency_swarm.tools import BaseTool
from pydantic import Field
import os

# Constants defined globally (not in Pydantic Field)
ACCOUNT_ID = "my_account_id"

class MyTool(BaseTool):
    """
    Brief description of tool functionality.
    This docstring becomes the tool description for the agent.
    """
    # Variable fields using Pydantic Field
    input_text: str = Field(
        ..., description="Description for the agent to understand usage"
    )

    class ToolConfig:
        strict: bool = False                # Enable strict mode (optional)
        one_call_at_a_time: bool = False   # Prevent parallel calls (optional)

    def run(self):
        """
        Execute the tool's main functionality.
        Must return a string result.
        """
        # Access API keys from environment
        api_key = os.getenv("MY_API_KEY")

        # Tool logic here
        result = do_something(self.input_text, api_key)

        return f"Tool executed: {result}"

# Test case (required)
if __name__ == "__main__":
    tool = MyTool(input_text="test")
    print(tool.run())
```

### 3. Agencies

**Agencies** are collections of agents that work together. They:

- Define communication flows between agents
- Have a shared manifesto (instructions for all agents)
- Specify an entry point agent (first in agency_chart)
- Support directional communication (left → right in chart)

**Agency Structure:**

```python
from agency_swarm import Agency

agency = Agency([
    ceo,              # Entry point (user talks to CEO)
    [ceo, dev],       # CEO can initiate chat with Developer
    [ceo, va],        # CEO can initiate chat with Virtual Assistant
    [dev, va]         # Developer can initiate chat with VA
],
shared_instructions='agency_manifesto.md',  # Shared for all agents
temperature=0.5,                            # Default for all agents
max_prompt_tokens=25000                     # Default for all agents
)

# Run in terminal
agency.run_demo()

# Run in web interface
agency.demo_gradio(height=900)

# Get completion programmatically
result = agency.get_completion("Create a new website")
```

### 4. Communication Flows

Communication in Agency Swarm is **directional** (left → right):

- `[ceo, dev]`: CEO can talk to Developer, Developer can respond
- Developer **cannot** initiate conversation with CEO
- `[dev, va]`: Developer can talk to VA, VA can respond
- This creates a clear hierarchy and prevents circular dependencies

### 5. State Management

- **Agent State**: Persisted in `settings.json` (OpenAI Assistant IDs, configs)
- **Thread State**: Managed by Thread class, optional custom storage via callbacks
- **Shared State**: `SharedState` class for cross-tool data sharing
- **File State**: File IDs embedded in filenames (e.g., `file_xyz123.txt`)

---

## Development Workflows

### Creating a New Tool

1. **Create tool file** in appropriate agent's `tools/` folder:
   ```
   agency_name/agent_name/tools/MyNewTool.py
   ```

2. **Implement the tool** following the pattern:
   ```python
   from agency_swarm.tools import BaseTool
   from pydantic import Field
   import os
   from dotenv import load_dotenv

   load_dotenv()

   class MyNewTool(BaseTool):
       """Clear description of what this tool does."""

       field_name: str = Field(..., description="Field description for agent")

       def run(self):
           # Implementation here
           return "Result as string"

   if __name__ == "__main__":
       tool = MyNewTool(field_name="test")
       print(tool.run())
   ```

3. **Add to agent's tools list** in agent class:
   ```python
   from .tools.MyNewTool import MyNewTool

   class MyAgent(Agent):
       def __init__(self):
           super().__init__(
               tools=[ExistingTool, MyNewTool]  # Don't overwrite existing
           )
   ```

4. **Update requirements.txt** if new packages are needed

5. **Test the tool** using the test case in `if __name__ == "__main__"` block

### Creating a New Agent

1. **Use CLI** to create agent template:
   ```bash
   agency-swarm create-agent-template --name "AgentName" --description "Agent Description" --path "./my_agency"
   ```

   This creates:
   ```
   my_agency/
   ├── agency_manifesto.md
   └── AgentName/
       ├── __init__.py
       ├── AgentName.py
       ├── instructions.md
       ├── files/
       ├── schemas/
       └── tools/
   ```

2. **Define agent class** in `AgentName.py`:
   ```python
   from agency_swarm import Agent

   class AgentName(Agent):
       def __init__(self):
           super().__init__(
               name="AgentName",
               description="Brief description of agent role",
               instructions="./instructions.md",
               tools_folder="./tools",
               files_folder="./files",
               schemas_folder="./schemas"
           )
   ```

3. **Write instructions** in `instructions.md`:
   ```markdown
   # Agent Role

   Description of the agent's role in the agency.

   # Goals

   1. Goal 1 aligned with agency mission
   2. Goal 2 aligned with agency mission
   3. Goal 3 aligned with agency mission

   # Process Workflow

   1. First step in the agent's workflow
   2. Second step (may involve communication with other agents)
   3. Third step (may involve using specific tools)
   4. Final step (deliver results)
   ```

4. **Create tools** in `tools/` folder following tool creation workflow

5. **Import agent** in agency file:
   ```python
   from AgentName import AgentName
   ```

### Creating a New Agency

1. **Create agency folder structure**:
   ```
   my_agency/
   ├── agency.py
   ├── agency_manifesto.md
   ├── requirements.txt
   ├── Agent1/
   ├── Agent2/
   └── Agent3/
   ```

2. **Define agency** in `agency.py`:
   ```python
   from agency_swarm import Agency
   from Agent1 import Agent1
   from Agent2 import Agent2

   agent1 = Agent1()
   agent2 = Agent2()

   agency = Agency([
       agent1,
       [agent1, agent2]
   ], shared_instructions='agency_manifesto.md')

   if __name__ == "__main__":
       agency.run_demo()
   ```

3. **Write manifesto** in `agency_manifesto.md`:
   ```markdown
   # Agency Description

   Brief description of the agency's purpose.

   # Mission Statement

   Concise statement of agency's purpose and guiding principles.

   # Operating Environment

   Description of the environment where the agency operates.
   ```

4. **Add dependencies** to `requirements.txt`

5. **Test agency** using `agency.run_demo()`

### Using Genesis Agency

The **Genesis Agency** can autonomously create agencies and agents:

```bash
# Start Genesis Agency
agency-swarm genesis --openai_key "YOUR_API_KEY"
```

Provide:
- Mission and goals
- Agents needed and their roles
- Communication flows
- Tools/APIs each agent should access

Genesis will create the complete agency structure automatically.

### Importing Pre-built Agents

```bash
# List available agents
agency-swarm import-agent

# Import specific agent
agency-swarm import-agent --name "Devid" --destination "./"
```

Currently available: `Devid` (Software Developer), `BrowsingAgent` (Web Browser)

---

## Coding Conventions

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Agents | PascalCase | `GenesisCEO`, `Devid`, `BrowsingAgent` |
| Tools | PascalCase + Descriptive | `FileWriter`, `SendMessage`, `CreateAgentTemplate` |
| Agent Folders | PascalCase | `AgentName/` |
| Tool Files | PascalCase | `MyTool.py` |
| Other Folders | snake_case | `tools/`, `files/`, `schemas/` |
| Python Modules | snake_case | `agency.py`, `thread.py`, `streaming.py` |
| Variables | snake_case | `agent_name`, `tool_config`, `api_key` |
| Constants | UPPER_SNAKE_CASE | `ACCOUNT_ID`, `API_BASE_URL` |

### File Organization

**Standard Agent Structure:**
```
AgentName/
├── __init__.py              # Export agent class
├── AgentName.py             # Agent class definition
├── instructions.md          # Agent instructions (markdown)
├── requirements.txt         # Agent-specific dependencies (optional)
├── files/                   # Files uploaded to OpenAI
├── schemas/                 # OpenAPI schemas → auto-converted to tools
└── tools/                   # Custom tools
    ├── ToolName1.py
    ├── ToolName2.py
    └── __init__.py
```

**Standard Agency Structure:**
```
agency_name/
├── agency.py                # Main agency definition
├── agency_manifesto.md      # Shared instructions
├── requirements.txt         # All dependencies
├── settings.json            # Auto-generated (agent state)
├── Agent1/
├── Agent2/
└── Agent3/
```

### Code Style

1. **Follow PEP 8** for Python code style
2. **Use type hints** where appropriate
3. **Write clear docstrings**:
   - Agent classes: Describe role and capabilities
   - Tools: Describe what the tool does (becomes agent-facing description)
   - Methods: Describe parameters and return values
4. **No placeholders**: All code must be production-ready
5. **Environment variables**: Access API keys via `os.getenv()` in `run()` method
6. **Global constants**: Define above class, not in Pydantic `Field`
7. **Test cases**: Include in `if __name__ == "__main__"` block

### Tool-Specific Conventions

```python
from agency_swarm.tools import BaseTool
from pydantic import Field
import os
from dotenv import load_dotenv

load_dotenv()  # Always load environment variables

# Constants defined globally
CONSTANT_VALUE = "value"

class ToolName(BaseTool):
    """
    Single-line description for the agent.
    Explains what the tool does and when to use it.
    """

    # Variable fields with descriptive Field annotations
    field_name: str = Field(
        ...,  # Required field
        description="Clear description for the agent"
    )

    optional_field: str = Field(
        default="default_value",
        description="Optional field description"
    )

    class ToolConfig:
        """Optional configuration"""
        strict: bool = False                # Strict mode
        one_call_at_a_time: bool = False   # Sequential execution

    def run(self) -> str:
        """
        Execute tool logic.
        Access environment variables here.
        """
        api_key = os.getenv("API_KEY")

        # Logic here
        result = perform_action(self.field_name, api_key)

        # Must return string
        return f"Action completed: {result}"

# Required test case
if __name__ == "__main__":
    tool = ToolName(field_name="test")
    print(tool.run())
```

### Agent-Specific Conventions

```python
from agency_swarm import Agent
from .tools.Tool1 import Tool1
from .tools.Tool2 import Tool2

class AgentName(Agent):
    """
    Brief description of agent role and capabilities.
    """

    def __init__(self):
        super().__init__(
            name="AgentName",
            description="Concise role description for other agents",
            instructions="./instructions.md",
            tools=[Tool1, Tool2],  # List of tool classes (not instances)
            tools_folder="./tools",
            files_folder="./files",
            schemas_folder="./schemas",
            temperature=0.5,
            max_prompt_tokens=25000,
            model="gpt-4o"
        )

    def response_validator(self, message):
        """
        Optional: Validate agent responses.
        Return validated message or raise ValueError.
        """
        return message
```

### Instructions Format

**instructions.md template:**

```markdown
# Agent Role

Detailed description of the agent's role within the agency.

# Goals

1. Primary goal aligned with agency mission
2. Secondary goal
3. Tertiary goal

# Process Workflow

1. **Step 1**: Detailed description of first step
   - Sub-step or consideration
   - When to use specific tools

2. **Step 2**: Collaboration with other agents
   - Which agent to communicate with
   - What information to request

3. **Step 3**: Task execution using tools
   - Which tools to use
   - Expected outcomes

4. **Step 4**: Deliver results
   - Format of deliverables
   - Communication back to requesting agent
```

### Best Practices

1. ✅ **DO**: Write production-ready code with no placeholders
2. ✅ **DO**: Use web search to identify best packages/APIs
3. ✅ **DO**: Prefer API wrapper packages over direct `requests` calls
4. ✅ **DO**: Add test cases to all tools
5. ✅ **DO**: Load environment variables with `load_dotenv()`
6. ✅ **DO**: Define constants globally, not in `Field()`
7. ✅ **DO**: Return strings from `run()` methods
8. ✅ **DO**: Add all new packages to `requirements.txt`
9. ✅ **DO**: Use descriptive Field descriptions for agents
10. ✅ **DO**: Follow the file creation order: tools → agents → agency → requirements

11. ❌ **DON'T**: Create placeholders or incomplete code
12. ❌ **DON'T**: Initialize tools in agent tools list (use classes)
13. ❌ **DON'T**: Overwrite existing tools when adding new ones
14. ❌ **DON'T**: Output code snippets in chat (always create/modify files)
15. ❌ **DON'T**: Access API keys at class level (use in `run()` method)
16. ❌ **DON'T**: Use placeholders for API keys/tokens
17. ❌ **DON'T**: Return non-string values from tools

---

## Common Tasks

### Task 1: Add a New Tool to an Existing Agent

```bash
# 1. Create tool file
# Path: my_agency/MyAgent/tools/NewTool.py

# 2. Implement tool (see Tool Structure section)

# 3. Update agent class
# Path: my_agency/MyAgent/MyAgent.py
# Add: from .tools.NewTool import NewTool
# Update tools list: tools=[ExistingTool, NewTool]

# 4. Update requirements.txt if needed

# 5. Test tool
python my_agency/MyAgent/tools/NewTool.py
```

### Task 2: Modify Agent Instructions

```bash
# Edit instructions.md file
# Path: my_agency/MyAgent/instructions.md

# Follow the template:
# - Agent Role
# - Goals
# - Process Workflow

# Changes take effect when agent is reinitialized
```

### Task 3: Add Communication Flow Between Agents

```python
# In agency.py, update agency_chart:

agency = Agency([
    agent1,
    [agent1, agent2],  # Existing flow
    [agent2, agent3]   # New flow: agent2 can talk to agent3
], shared_instructions='agency_manifesto.md')
```

### Task 4: Convert OpenAPI Schema to Tools

```python
# Option 1: Place schema in agent's schemas/ folder
# Auto-converted when agent initializes

# Option 2: Use ToolFactory programmatically
from agency_swarm.tools import ToolFactory
import requests

# From URL
schema = requests.get("https://api.example.com/openapi.json").json()
tools = ToolFactory.from_openapi_schema(schema)

# From file
with open("schemas/schema.json") as f:
    tools = ToolFactory.from_openapi_schema(f.read())

# Use in agent
agent = Agent(name="MyAgent", tools=tools)
```

### Task 5: Enable Code Interpreter or File Search

```python
from agency_swarm import Agent
from agency_swarm.tools import CodeInterpreter, FileSearch

agent = Agent(
    name="DataAnalyst",
    tools=[CodeInterpreter, FileSearch],  # OpenAI-provided tools
    files_folder="./files"  # Files for FileSearch
)
```

### Task 6: Run Agency in Different Modes

```python
# Terminal mode
agency.run_demo()

# Web interface (Gradio)
agency.demo_gradio(height=900)

# Programmatic completion
result = agency.get_completion("Task description")

# Streaming completion
for chunk in agency.get_completion_stream("Task description"):
    print(chunk)

# Async mode
agency = Agency([...], async_mode='threading')  # or 'tools_threading'
```

### Task 7: Access Shared State in Tools

```python
from agency_swarm.tools import BaseTool
from pydantic import Field

class SetStateTool(BaseTool):
    """Stores data in shared state."""
    key: str = Field(..., description="State key")
    value: str = Field(..., description="State value")

    def run(self):
        self.shared_state.set(self.key, self.value)
        return f"Set {self.key} to {self.value}"

class GetStateTool(BaseTool):
    """Retrieves data from shared state."""
    key: str = Field(..., description="State key to retrieve")

    def run(self):
        value = self.shared_state.get(self.key)
        return f"Value for {self.key}: {value}"
```

### Task 8: Debug Agent Behavior

```python
# 1. Check settings.json for agent configuration
# Location: my_agency/settings.json

# 2. Enable verbose logging
import logging
logging.basicConfig(level=logging.DEBUG)

# 3. Review agent instructions
# Location: my_agency/MyAgent/instructions.md

# 4. Test tools individually
python my_agency/MyAgent/tools/MyTool.py

# 5. Check thread history (if using custom thread callbacks)
```

### Task 9: Deploy Agency in Production

```python
# Use backend completion method
from agency_swarm import Agency
from MyAgent1 import MyAgent1
from MyAgent2 import MyAgent2

agent1 = MyAgent1()
agent2 = MyAgent2()

agency = Agency([
    agent1,
    [agent1, agent2]
], shared_instructions='agency_manifesto.md')

# Get completion
result = agency.get_completion("User request here")

# Or use with parsing
from pydantic import BaseModel

class OutputFormat(BaseModel):
    field1: str
    field2: int

result = agency.get_completion_parse("Request", OutputFormat)
# Returns parsed OutputFormat instance
```

### Task 10: Update OpenAI API Key

```python
# Option 1: Environment variable
export OPENAI_API_KEY="sk-..."

# Option 2: In code
from agency_swarm import set_openai_key
set_openai_key("sk-...")

# Option 3: .env file
# Create .env file:
OPENAI_API_KEY=sk-...

# Load in code:
from dotenv import load_dotenv
load_dotenv()
```

---

## Testing

### Running Tests

```bash
# Run all tests
python -m unittest discover tests

# Run specific test file
python -m unittest tests.test_agency

# Run with verbose output
python -m unittest discover tests -v
```

### Test Structure

```
tests/
├── test_agency.py           # Agency creation and communication tests
├── test_tool_factory.py     # Tool conversion tests
├── data/
│   ├── files/              # Test files
│   ├── schemas/            # Test OpenAPI schemas
│   └── tools/              # Test tools
└── demos/                  # Demo scripts
```

### Writing Tool Tests

Every tool should include a test case:

```python
if __name__ == "__main__":
    # Test basic functionality
    tool = MyTool(field_name="test_value")
    result = tool.run()
    print(f"Test result: {result}")

    # Test edge cases
    tool2 = MyTool(field_name="")
    try:
        result2 = tool2.run()
        print(f"Edge case result: {result2}")
    except Exception as e:
        print(f"Expected error: {e}")
```

### CI/CD

GitHub Actions workflows:

- **test.yml**: Runs unit tests on push/PR
- **docs.yml**: Builds and deploys documentation
- **publish.yml**: Publishes to PyPI on release
- **close-issues.yml**: Automated issue management

---

## Contributing

### Contributing New Agents

Follow the guidelines in `CONTRIBUTING.md`:

1. **Location**: `agency_swarm/agents/AgentName/`
2. **Structure**: Use CamelCase for names
3. **Required files**:
   - `AgentName.py` (agent class)
   - `__init__.py` (package init)
   - `instructions.md` (agent instructions)
   - `tools/` directory
4. **Import tools** from `agency_swarm/tools/` when possible
5. **Test thoroughly** before submitting

### Contributing New Tools

1. **Create tool** following BaseTool pattern
2. **Add test case** in `if __name__ == "__main__"`
3. **Document clearly** with docstring and Field descriptions
4. **Production-ready**: No placeholders
5. **Environment variables**: Access in `run()` method

### Pull Request Process

1. Fork the repository
2. Create feature branch: `git checkout -b feature/my-feature`
3. Make changes following conventions
4. Add/update tests
5. Update documentation if needed
6. Commit: `git commit -m "Add feature: description"`
7. Push: `git push origin feature/my-feature`
8. Create Pull Request with clear description

---

## Important Notes

### Critical Rules

1. **NEVER output code in chat** - Always create/modify actual files
2. **NO PLACEHOLDERS** - All code must be production-ready
3. **Tools return strings** - `run()` method must return `str`
4. **Tool classes, not instances** - Pass class to agent, not instance
5. **API keys in environment** - Access via `os.getenv()` in `run()`
6. **Follow file creation order** - Tools → Agents → Agency → Requirements
7. **Don't overwrite tools** - Append to tools list, don't replace

### Environment Variables

Always use environment variables for sensitive data:

```python
import os
from dotenv import load_dotenv

load_dotenv()

API_KEY = os.getenv("API_KEY")
if not API_KEY:
    raise ValueError("API_KEY environment variable not set")
```

### OpenAI API Usage

- **Model defaults**: gpt-4o for most agents
- **Token limits**: max_prompt_tokens controls conversation history
- **Temperature**: 0.0-1.0, lower = more deterministic
- **Rate limits**: OpenAI enforces rate limits, handle in production

### State Persistence

- **settings.json**: Auto-generated, stores Assistant IDs
- **DO NOT** manually edit `settings.json` unless necessary
- **DO NOT** commit `settings.json` to version control (add to `.gitignore`)
- **Shared state**: Temporary, not persisted between runs

### File Management

- **Files uploaded to OpenAI** have IDs appended to filenames
- **Files in `files/` folder** are auto-uploaded when agent initializes
- **File Search tool** requires files to be uploaded
- **Code Interpreter** has access to uploaded files

### Communication Flows

- **Directional**: Left → right in agency_chart
- **Entry point**: First agent in chart (user interface)
- **Cannot reverse**: Agent on right cannot initiate with agent on left
- **Design carefully**: Plan communication hierarchy before implementing

### Performance Considerations

- **Async modes**: `threading` or `tools_threading` for parallel execution
- **Streaming**: Use `get_completion_stream()` for real-time updates
- **Token usage**: Monitor with callbacks, optimize prompt lengths
- **Rate limiting**: Implement exponential backoff for API calls

### Common Pitfalls

1. ❌ Initializing tools in agent class: `tools=[MyTool()]`
   ✅ Correct: `tools=[MyTool]`

2. ❌ Returning non-string from tools: `return {"result": "value"}`
   ✅ Correct: `return "result: value"`

3. ❌ Defining API keys in Field: `Field(default=os.getenv("KEY"))`
   ✅ Correct: Access in `run()` method

4. ❌ Creating placeholder code: `# TODO: implement this`
   ✅ Correct: Full implementation from the start

5. ❌ Overwriting existing tools: `tools=[NewTool]`
   ✅ Correct: `tools=[OldTool, NewTool]`

### Security Considerations

- **Never hardcode API keys** - Always use environment variables
- **Validate user inputs** - Use Pydantic validation
- **Sanitize file operations** - Prevent path traversal
- **Rate limit API calls** - Implement backoff strategies
- **Review generated code** - Especially from Genesis Agency

---

## Quick Reference

### CLI Commands

```bash
# Create agent template
agency-swarm create-agent-template --name "AgentName" --description "Description"

# Import pre-built agent
agency-swarm import-agent --name "Devid" --destination "./"

# Start Genesis Agency
agency-swarm genesis --openai_key "YOUR_API_KEY"
```

### Key Classes

```python
from agency_swarm import Agency, Agent, set_openai_key
from agency_swarm.tools import BaseTool, ToolFactory
from agency_swarm.tools import CodeInterpreter, FileSearch
```

### Package Dependencies

```
openai==1.51.2
pydantic==2.8.2
docstring_parser==0.16
datamodel-code-generator==0.26.1
deepdiff==6.7.1
termcolor==2.4.0
python-dotenv==1.0.1
rich==13.7.1
jsonref==1.1.0
```

### Useful Links

- **Docs**: https://vrsen.github.io/agency-swarm/
- **GitHub**: https://github.com/VRSEN/agency-swarm
- **Discord**: https://discord.gg/cw2xBaWfFM
- **OpenAI Assistants API**: https://platform.openai.com/docs/assistants/overview
- **Pydantic Docs**: https://docs.pydantic.dev/

---

## Document History

- **Version 1.0** (2026-01-18): Initial creation based on Agency Swarm v0.3.1
- **Status**: Active - This document should be updated as the codebase evolves

---

**For AI Assistants**: This document is your primary reference when working with Agency Swarm. Always prioritize the patterns and conventions described here. When in doubt, consult the actual source code in `agency_swarm/` or the official documentation. Never create placeholder code - all implementations must be production-ready.
