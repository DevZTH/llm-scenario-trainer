# LLM Scenario Trainer

**English** · [Русский](ru_docs/Readme.md)

LLM Scenario Trainer helps relationship managers practice conversations with a simulated client in guided sales scenarios. The project includes a FastAPI backend, a React interface, a command-line client, and a standalone offline evaluation suite.

## Prerequisites

- Python with `venv` support
- Node.js and npm for the React interface
- Access to an OpenAI-compatible LLM endpoint, such as a local Ollama instance, OpenRouter, or OpenAI

> With Python 3.14, LangChain dependencies may emit a Pydantic V1 compatibility warning. Python 3.11–3.13 is preferred.

## Installation

Run these commands from the repository root.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt

cp backend/.env.example backend/.env
```

Install the web interface dependencies.

```bash
cd chat
npm install
cd ..
```

## LLM configuration

The backend reads its settings from `backend/.env`. The template already includes settings for a local Ollama instance.

```env
CHAT_LLM_MODEL=gemma4:12b
CHAT_LLM_BASE_URL=http://localhost:11434/v1
CHAT_LLM_API_KEY=ollama
```

Make sure Ollama is running and download the model before starting the app.

```bash
ollama pull gemma4:12b
```

To use OpenAI, update these values in `backend/.env`.

```env
CHAT_LLM_MODEL=gpt-4o-mini
CHAT_LLM_BASE_URL=https://api.openai.com/v1
CHAT_LLM_API_KEY=<your_api_key>
```

To use OpenRouter, update the same values.

```env
CHAT_LLM_MODEL=google/gemini-3.5-flash-lite
CHAT_LLM_BASE_URL=https://openrouter.ai/api/v1
CHAT_LLM_API_KEY=sk-or-v1-<your_key>
```

Keep `backend/.env` and API keys out of Git. If `sqlite_vec` is unavailable, set `CHAT_CHAT_STORAGE_MODE=sqlite` in `backend/.env` to use SQLite storage with semantic search disabled.

## Run the API and web interface

Start the backend in the first terminal.

```bash
source .venv/bin/activate
bash backend/run.sh
```

Once the backend is running, you can open the [Swagger UI](http://127.0.0.1:8000/docs) or the [health endpoint](http://127.0.0.1:8000/api/v1/health).

Start the web interface in a second terminal.

```bash
cd chat
npm run dev
```

Open the address printed by Vite, usually <http://127.0.0.1:5173>. The interface uses `http://127.0.0.1:8000/api/v1` by default. Set `VITE_API_BASE_URL` to override the API address.

```bash
cd chat
VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1 npm run dev
```

## Command-line client

The command-line client calls the LLM directly through LangChain and keeps conversation history for the lifetime of the process.

```bash
bash backend/run_cli.sh
```

Use `--show-signal` to print the avatar's `state`, `trust`, `purchase_probability`, and `done` after each reply.

```bash
bash backend/run_cli.sh --show-signal
```

Run `bash backend/run_cli.sh --help` to see the available options.

| Chat command | Action |
| --- | --- |
| `/analyze` | Ask the supervisor to analyze the entire current conversation. |
| `/reset` | Clear the history and start a new conversation. |
| `/quit`, `/exit`, `/q` | Exit the command-line client. |

## Development checks

Install the test dependencies and run the tests.

```bash
source .venv/bin/activate
python -m pip install -r backend/requirements-dev.txt
pytest -q tests
```

List the available evaluation datasets.

```bash
python -m evals.cli list-datasets
```

For API, environment variable, storage, and Langfuse details, see the [backend README](backend/README.md). See also the [backend architecture](backend/architecture.md) and [agent architecture](<agent architech.md>).
