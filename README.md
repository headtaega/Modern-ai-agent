Modern AI Agent

A lightweight Python-based AI coding agent that uses LLM function calling to read, edit, and execute code.

Features

- Read and inspect files
- Create and modify files
- Execute Python scripts
- LLM-powered function calling
- Iterative task execution

Tech Stack

Python · OpenRouter · OpenAI SDK · UV

Installation

git clone https://github.com/headtaega/Modern-ai-agent.git
cd Modern-ai-agent
uv sync

Configuration

Create a ".env" file:

OPENROUTER_API_KEY=your_api_key

Get your API key from "OpenRouter" (https://openrouter.ai/).

Usage

Run the agent with a natural-language instruction:

uv run main.py "Analyze the project"
uv run main.py "Create a hello.py file"
uv run main.py "Run the calculator"

Enable verbose mode:

uv run main.py "Analyze the project" --verbose

Testing

uv run pytest

License

MIT

Author: "@headtaega" (https://github.com/headtaega)