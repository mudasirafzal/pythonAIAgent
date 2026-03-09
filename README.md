## Python AI Research Agent

This project is a simple command-line **AI research assistant** built with LangChain.  
It uses an LLM (OpenAI by default) plus web tools (DuckDuckGo and Wikipedia) to research a topic and return a **structured JSON response**.

---

### Features

- **Interactive CLI**: prompts you with `What can i help you research?`.
- **Tool-using agent**:
  - `search`: DuckDuckGo web search via `DuckDuckGoSearchRun`.
  - `wikipedia`: targeted Wikipedia lookup via `WikipediaQueryRun`.
- **Structured output** using a Pydantic model:
  - `topic`
  - `summary`
  - `sources`
  - `tools_used`
- **Environment-based configuration** via `.env` file for API keys.

---

### Project Structure

- `main.py`  
  Entry point. Loads environment variables, defines the `ResearchResponse` Pydantic model, builds the LangChain agent, runs the agent, and parses the output into a structured object.

- `tools.py`  
  Defines and configures the tools used by the agent:
  - `search_tool` (DuckDuckGo)
  - `wiki_tool` (Wikipedia)

- `requirements.txt`  
  Python dependencies for the project.

- `.env`  
  Stores API keys for providers (not committed to version control).

---

### Requirements

- Python **3.11** (recommended; current code may show warnings on 3.14 due to Pydantic v1).
- An OpenAI API key (and optionally an Anthropic API key).

---

### Setup

1. **Clone / open the project**

   ```bash
   cd /path/to/PythonAIAgentFromScratch
   ```

2. **Create and activate a virtual environment**

   ```bash
   # Recommended: Python 3.11
   python3.11 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   Create a `.env` file (or edit the existing one) in the project root:

   ```env
   OPENAI_API_KEY="your-openai-api-key"
   ANTHROPIC_API_KEY="your-anthropic-api-key-optional"
   ```

   - `OPENAI_API_KEY` is required for `ChatOpenAI`.
   - `ANTHROPIC_API_KEY` is only used if you switch to `ChatAnthropic`.

---

### Running the Agent

With the virtual environment activated:

```bash
python main.py
```

You will see a prompt:

```text
What can i help you research?
```

Type a question, for example:

```text
What are sharks
```

The agent will:

1. Use DuckDuckGo and/or Wikipedia tools as needed.
2. Generate a structured JSON response matching the `ResearchResponse` schema.
3. Print the parsed `ResearchResponse` object to the console, e.g.:

```text
topic='Sharks' summary='...' sources=['Wikipedia'] tools_used=['wikipedia']
```

---

### Implementation Details

- **LLM**: `ChatOpenAI` with model `"gpt-4o-mini"` (configured in `main.py`).
- **Agent**:
  - Built using `create_tool_calling_agent` and `AgentExecutor` from `langchain_classic.agents`.
  - Prompt includes:
    - A system message describing the research role.
    - `chat_history` and `agent_scratchpad` placeholders for multi-step reasoning/tool use.
- **Output parsing**:
  - Uses `PydanticOutputParser` with the `ResearchResponse` model.
  - The agent is instructed to output exactly in the expected JSON format, which is then parsed.

---

### Customization

- **Change the LLM model**  
  In `main.py`, edit:

  ```python
  llm = ChatOpenAI(model="gpt-4o-mini")
  ```

- **Add more tools**  
  In `tools.py`, you can define new tools (e.g. file saving, additional APIs) and then register them in the `tools` list in `main.py`:

  ```python
  tools = [search_tool, wiki_tool, your_new_tool]
  ```

- **Modify the response schema**  
  Update the `ResearchResponse` Pydantic model in `main.py` and adjust the prompt instructions accordingly.

---

### Troubleshooting

- **Pydantic / Python 3.14 warning**  
  If you see:

  > Core Pydantic V1 functionality isn't compatible with Python 3.14 or greater.

  Use Python 3.11:

  ```bash
  python3.11 -m venv venv
  source venv/bin/activate
  pip install -r requirements.txt
  ```

- **Missing dependencies (e.g. `ddgs`)**  
  Ensure everything in `requirements.txt` is installed:

  ```bash
  pip install -r requirements.txt
  ```

---

### License
Mudasir Afzal