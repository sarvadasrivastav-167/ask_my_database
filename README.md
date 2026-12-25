# Ask My Database

Ask questions about your CSV data in plain English. The CSV files are loaded
into a SQLite database, and an AI agent answers by writing and running SQL.

- **Backend:** Python, FastAPI and LangChain, using an OpenAI model.
- **Frontend** (`frontend/`): a React (Vite) chat UI. It only talks to the
  backend under `/api`; it never touches SQLite or OpenAI, and no `.env`
  values reach the browser.

## First-time setup

You need [Node.js](https://nodejs.org) and [uv](https://docs.astral.sh/uv/),
which also downloads Python 3.12 for you. Use Python 3.12: the pinned
packages do not install on 3.13.

Run everything from the project root (the folder that contains `main.py`).

**1. Install the dependencies**

macOS (Terminal):

```bash
brew install uv
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt
cd frontend
npm ci
cd ..
```

Windows (PowerShell):

```powershell
winget install --id=astral-sh.uv -e    # then open a new PowerShell window
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
cd frontend
npm ci
cd ..
```

`.venv` and `node_modules` only work on the operating system that created
them. Don't copy them between machines; run the setup again instead.

**2. Add your OpenAI key**

Create a file named `.env` in the project root:

```
OPENAI_API_KEY=your-key-here
```

**3. Add your data**

Create a `data` folder in the project root and put at least one `.csv` file
in it. No data is included in the repository, and the agent will not start
without a CSV. Each file is loaded as a table when the backend starts.

The agent sends your questions and query results to OpenAI, so only use data
you are allowed to share with it.

## Run (two terminals, from the project root)

**1. Backend (FastAPI, port 8000)**

macOS:

```bash
.venv/bin/python -m uvicorn backend.api.main:app --reload --port 8000
```

Windows:

```powershell
.venv\Scripts\python -m uvicorn backend.api.main:app --reload --port 8000
```

Wait for `Application startup complete`. API docs: http://127.0.0.1:8000/docs

**2. Frontend (Vite, port 5173)**

macOS and Windows:

```
cd frontend
npm run dev
```

Open the URL Vite prints (http://localhost:5173, or 5174 if 5173 is busy).
Press `Ctrl+C` in each terminal to stop. If the page says the agent is
unavailable, http://127.0.0.1:8000/api/health shows the reason.

In development Vite proxies `/api` to `http://127.0.0.1:8000`, so no CORS
setup is needed. To point at another backend, run this in `frontend`:

```bash
# macOS
API_PROXY_TARGET=http://host:port npm run dev
```

```powershell
# Windows
$env:API_PROXY_TARGET="http://host:port"; npm run dev
```

**Without the web page:** to chat in the terminal, run
`.venv/bin/python main.py` (macOS) or `.venv\Scripts\python main.py`
(Windows), and type `exit` to quit.

## Production build

macOS and Windows:

```
cd frontend
npm run build      # outputs frontend/dist
```

Serve `dist/` from any static host and either reverse-proxy `/api` to the
backend or build with `VITE_API_BASE_URL=https://api.example.com` and add
that site's origin to `FRONTEND_ORIGINS` in the backend `.env`.

## Things to know

- **Conversation memory is in-memory.** The agent uses LangGraph's
  `InMemorySaver`; restarting the backend erases what the agent remembers.
  Questions and metrics survive (they are in `agent_runs`), so old chats
  still appear in the sidebar, but answers are gone and a follow-up starts
  without earlier context. The UI shows a notice in that case.
- **Tool output is never sent to the browser.** Query results and schema
  samples can contain patient data, so "Agent Actions" shows tool name,
  input (e.g. the SQL), status and output size only.
- **Cost is shown as "unknown"** when the model did not report token usage
  for every LLM call, rather than as $0.
- One question at a time per conversation: a second request for a
  conversation that is still answering gets HTTP 409.
- `npm install` may warn that esbuild's install script was not run
  (npm `allow-scripts`). Builds work without it; run
  `npm approve-scripts esbuild` if you want to silence the warning.
