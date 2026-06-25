# Somewhat Simple AI Agent

A somewhat simple, yet autonomous, AI coding agent built with Python and the [Google GenAI SDK](https://github.com/googleapis/python-genai). Powered by the Gemini API (`gemini-2.5-flash`), this agent is capable of taking a user prompt and autonomously navigating a codebase to solve problems, find bugs, and execute fixes.

The agent interacts with the environment through a set of explicitly defined tools (Function Calling):
- **List files and directories**: To explore the repository.
- **Read file contents**: To inspect source code and understand existing logic.
- **Write/Overwrite files**: To implement bug fixes or create new files.
- **Execute Python files**: To run tests, verify functionality, or run applications (with a 30-second timeout guardrail).

The repository also includes a `calculator/` directory which serves as a dummy application to test the AI agent's debugging and coding capabilities.

## Setup Instructions

1. **Install `uv`** (if you haven't already):
   This project uses [`uv`](https://github.com/astral-sh/uv) for fast Python package and dependency management.
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. **Set up your Environment Variables**:
   Create a `.env` file in the root directory and add your Google Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

3. **Run the Agent**:
   You can run the agent by passing your prompt as a command-line argument. Use the `--verbose` flag to see a step-by-step breakdown of token usage and the exact function calls the AI is making under the hood.

   ```bash
   uv run main.py "what files are in the pkg directory?" --verbose
   uv run main.py "run the tests in the calculator app" --verbose
   uv run main.py "Fix the bug in the calculator where 3 + 7 * 2 evaluates to 20 instead of 17" --verbose
   ```

## Project Structure

- `main.py`: The entry point and main loop for the AI agent.
- `prompts.py`: Contains the system instructions for the autonomous agent.
- `call_function.py`: Tool definitions and mappings for the LLM to use.
- `functions/`: Implementations of the individual tools (`get_files_info`, `get_file_content`, `run_python_file`, `write_file`).
- `calculator/`: A sample application to test the AI agent on.
