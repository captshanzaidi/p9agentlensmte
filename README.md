# AgentLens

AI-Powered LLM Discovery for Agentic Workflows — a Streamlit application that helps developers, researchers, and AI students discover and compare Large Language Models (LLMs) specifically suited for agentic AI projects and workflows.

## Features

- **🌐 Web Search** — Search the latest LLM information using OpenAI's Responses API with built-in web search or DuckDuckGo
- **💻 Local Ollama Integration** — Discover and compare locally running Ollama models
- **🔍 Natural Language Queries** — Ask in plain English what LLM you need for your project
- **📊 Structured Output** — Get recommendations with Model Name, Description, Parameters, Key Features, and Tool/Function Calling Support

## Installation

```bash
pip install -r requirements.txt
```

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_api_key_here
```

The OpenAI API key enables the AI-powered search feature using the Responses API.

### Ollama Setup

Install and run Ollama locally:

```bash
# Install Ollama (macOS/Linux)
brew install ollama

# Or download from https://ollama.ai

# Pull some models
ollama pull llama3.2
ollama pull mistral
ollama pull codellama

# Start Ollama server
ollama serve
```

## Usage

```bash
streamlit run main.py
uv run python -m streamlit run app.py
```

Or simply:

```bash
python main.py
```

The app will open in your default browser at `http://localhost:8501`.

## How It Works

1. **Enter your query** — Describe what you're building (e.g., "I'm building a marketing agent")
2. **Select search mode** — Choose between web search, local models, or both
3. **Get recommendations** — Receive structured LLM recommendations with key metrics

## Tech Stack

- **Streamlit** — Web UI framework
- **OpenAI Responses API** — AI-powered web search
- **Ollama** — Local LLM management
- **DuckDuckGo Search** — Fallback web search
- **Pandas/Plotly** — Data display

## Project Structure

```
├── main.py              # Main Streamlit application
├── requirements.txt     # Python dependencies
├── pyproject.toml       # Project configuration
├── .env                 # Environment variables (create this)
└── README.md            # This file
```

## License

MIT"# p9agentlensmte" 
