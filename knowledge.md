# Google Agent Development Kit (ADK) Knowledge Object

## Overview
The Google Agent Development Kit (ADK) is an open-source, code-first Python toolkit designed for building, evaluating, and deploying sophisticated AI agents. It emphasizes fine-grained control, flexibility, and tight integration with Google Cloud services. ADK allows developers to define agent behavior, orchestration, and tool usage directly in code.

## Key Features
- **Rich Tool Ecosystem**: Supports pre-built tools, custom functions, and OpenAPI specs.
- **Code-First Development**: Agent logic and orchestration are defined in Python.
- **Modular Multi-Agent Systems**: Supports composing specialized agents into hierarchies.
- **Deployment**: Supports deployment on Cloud Run and Vertex AI Agent Engine.

## Architecture

### Agents (`src/google/adk/agents`)
Agents are the core building blocks. The base class is `BaseAgent`.
- **`BaseAgent`**: The abstract base class for all agents. Defines `run_async`, `run_live`, and lifecycle callbacks (`before_agent_callback`, `after_agent_callback`).
- **`LlmAgent`**: A concrete implementation of `BaseAgent` that uses an LLM. It manages the interaction with the model, instructions, and tool execution.
- **Other Agents**: `LangGraphAgent`, `ParallelAgent`, `SequentialAgent`, `RemoteAgent`, `LoopAgent`.

### Tools (`src/google/adk/tools`)
Tools provide capabilities to agents. The base class is `BaseTool`.
- **`BaseTool`**: Abstract base class. Defines `process_llm_request` (to add tool to LLM config) and `run_async` (client-side execution).
- **`GoogleSearchTool`**: A built-in tool for Gemini models to perform Google searches.
- **`FunctionTool`**: Wraps python functions as tools.
- **Other Tools**: `VertexAISearchTool`, `LangChainTool`, `McpTool`, `OpenApiTool`.

### Models (`src/google/adk/models`)
- **`BaseLlm`**: Abstract base class for LLM implementations.
- **`LLMRegistry`**: Manages registration and resolution of LLM classes based on model names.

### Flows (`src/google/adk/flows`)
Flows manage the execution logic within an `LlmAgent`.
- **`AutoFlow`**: Automatically handles tool calls and model responses in a loop.
- **`SingleFlow`**: A single-turn flow.

## Directory Structure
- `src/`: Source code.
  - `google/adk/`: Root package.
    - `agents/`: Agent implementations.
    - `tools/`: Tool implementations.
    - `models/`: Model interfaces.
    - `flows/`: Execution flows.
    - `memory/`: Memory management.
    - `evaluation/`: Evaluation tools.
- `tests/`: Unit tests.

## Dependencies
Key dependencies include:
- `google-genai`: Google GenAI SDK.
- `fastapi`: For web server components.
- `pydantic`: For data validation and settings.
- `google-cloud-aiplatform`: For Vertex AI integration.
- `opentelemetry`: For tracing and observability.

## Development
- **Build System**: `flit`
- **Testing**: `pytest`
- **Linting**: `pylint`, `pyink`
