# Azure Content Safety Demo

This demo shows how Azure Content Safety can protect LLM interactions for models running **outside** of Azure—providing the same enterprise-grade safety that Azure AI services offer.

## What This Demo Shows

1. **Without Content Safety** - Direct interaction with a local Ollama model (no protection)
2. **With Content Safety** - Same model, but with Azure Content Safety moderating both input and output

## Prerequisites

- Python 3.9+
- [Ollama](https://ollama.ai/) installed and running locally
- The `mistral` model pulled in Ollama (`ollama pull mistral`)
- An [Azure Content Safety](https://azure.microsoft.com/en-us/products/ai-services/ai-content-safety) resource

## Setup

1. **Clone and navigate to the project:**
   ```bash
   cd content-safety-demo
   ```

2. **Create your environment file:**
   ```bash
   cp .env.example .env
   ```

3. **Edit `.env` with your Azure Content Safety endpoint:**
   ```
   AZURE_CONTENT_SAFETY_ENDPOINT=https://your-resource.cognitiveservices.azure.com/
   ```

4. **Login to Azure CLI:**
   ```bash
   az login
   ```

5. **Activate the virtual environment:**
   ```bash
   source .venv/bin/activate
   ```

6. **Ensure Ollama is running:**
   ```bash
   ollama serve  # If not already running
   ```

## Running the Demo

Start Jupyter and open the notebook:

```bash
jupyter notebook content_safety_demo.ipynb
```

Or use VS Code, JupyterLab, or any other Jupyter-compatible environment.

## How It Works

The demo implements a simple pattern:

```
User Input → [Content Safety Check] → LLM → [Content Safety Check] → User Output
```

Azure Content Safety analyzes text for four categories:
- **Hate** - Discriminatory or hateful content
- **Violence** - Violent content
- **SelfHarm** - Self-harm related content  
- **Sexual** - Sexually explicit content

Each category returns a severity score (0-6). The demo blocks content with severity ≥ 2.

## Project Structure

```
content-safety-demo/
├── .env.example          # Template for environment variables
├── .gitignore            # Git ignore rules
├── .venv/                # Python virtual environment
├── content_safety_demo.ipynb  # Main demo notebook
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## Learn More

- [Azure Content Safety Documentation](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/)
- [Ollama Documentation](https://ollama.ai/)
