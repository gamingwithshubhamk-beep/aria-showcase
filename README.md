![Banner](banner.png)

# ARIA — Agentic Reasoning &amp; Intelligence Assistant

ARIA (Agentic Reasoning &amp; Intelligence Assistant) is an advanced local/cloud agent execution engine designed to coordinate multi-tool agentic loops. It runs on a client-server architecture using real-time WebSockets to stream thoughts, tool actions, and results into a futuristic frontend canvas.

---

## ⚙️ System Architecture

```mermaid
graph TD
    Client[index.html Web UI] <-->|WebSockets ws://localhost:8765| Server[agent.py Backend]
    Server -->|Orchestration| AgenticLoop[Agentic Loop run_agent]
    AgenticLoop -->|1. Query LLM| LLM{Ollama / Claude Fallback}
    LLM -->|Tool Call Request| Executor[Tool Executor]
    Executor -->|2. Local System Exec| Tools[7-Tool Suite]
    Tools -->|3. Output Feedback| AgenticLoop
    LLM -->|Final Response| Client
```

---

## 📂 Project Structure Blueprint

```text
ARIA/
├── agent.py      # Backend Agentic loop, Websocket server & Tool Suite
├── index.html    # Frontend glassmorphic split Canvas UI
└── setup.sh      # Dependency setup & Ollama status validator
```

---

## 🧠 Backend Engine Orchestration (`agent.py`)

### 1. WebSocket Server
Uses Python's `websockets` library to serve clients on `ws://localhost:8765` (`handle_client`).

### 2. LLM Orchestration
* **Ollama Integration**: Queries `localhost:11434/api/chat` using the `qwen2.5:7b` model. It features a custom schema adapter (`get_ollama_tools`) to translate Claude-style tool definitions to OpenAI/Ollama-compliant formatting.
* **Claude Fallback**: If Ollama is unavailable, the backend automatically forwards queries to Anthropic's Claude API (`call_claude`), maintaining a seamless connection.

### 3. The Agentic Loop (`run_agent`)
The model is prompted with a list of tools. When queried, it enters a `while` loop:
1. Calls the LLM to get the next step (Thought + Optional Tool Call).
2. Sends the thought to the frontend UI.
3. If a tool call is requested, it runs the tool locally, captures the output, sends a `tool_result` status to the UI, feeds the output back into the conversation history, and loops.
4. If no tool is called, the loop finishes and returns the final answer.

---

## 🛠️ Tool Execution Suite

The agent has access to 7 local system tools defined in the `TOOLS` array and executed in `execute_tool`:

| Tool Name | Description | Technical Implementation |
| :--- | :--- | :--- |
| **`web_search`** | Queries DuckDuckGo for instant answers. | HTTPS request via `aiohttp` to DuckDuckGo API |
| **`read_file`** | Reads file contents from the workspace. | Native Python file read (`Path.read_text`) |
| **`write_file`** | Writes/Creates files in the workspace. | Native file write. Triggers a `file_written` WebSocket event to sync with the Canvas. |
| **`run_python`** | Runs Python code and returns output. | Cross-platform interpreter resolution executing inside a subprocess. |
| **`run_shell`** | Runs arbitrary shell commands in workspace. | Runs commands via `subprocess.run` with shell support. |
| **`call_api`** | Makes GET, POST, PUT, DELETE HTTP queries. | Asynchronous HTTP requests using `aiohttp.ClientSession` |
| **`browse`** | Crawls pages and parses text content. | Headless Chromium automation via Python `playwright` |

---

## 🎨 Frontend Client (`index.html`)

### 1. Futuristic "Cyber Obsidian" Design
* Styled with a dark void palette (`#020204`), glassmorphic panels, glowing neon highlights, and custom CSS animations.
* Google Fonts pairing: **Space Grotesk** (display headings/logo) and **DM Sans** (body text).
* **Interactive Spotlight Glow**: A custom JavaScript mouse listener moves a radial spotlight gradient behind the glass panels tracking the cursor coordinates.

### 2. Interactive Split Canvas
* The interface splits **45/55** between the chat workspace and the interactive Canvas.
* **Multi-File Workspace Switcher**: The Canvas header has a dynamic select dropdown (`.canvas-file-select`). Every time the agent writes a file (HTML, CSS, Python, etc.) during a session, it is registered, enabling the user to switch files.
* **Code / Preview Tabs**: Renders HTML, SVGs, and Markdown inside a sandboxed `<iframe>` or custom formatted markdown divs in Preview Mode. Non-previewable formats (like `.py`, `.js`, `.json`) or custom toggles display code inside a line-wrapping, scrollable Code Mode container.
