# RAG Pipeline Project

This project is a simple Retrieval-Augmented Generation (RAG) demo built with Python and notebook-based workflows.

## What it does

The notebook shows how to:
- create sample documents
- load text files from the `data` folder
- load spreadsheet rows into documents
- create embeddings using SentenceTransformers
- build a FAISS vector index
- retrieve relevant documents for a query
- optionally generate answers with an LLM

## Project structure

```text
first-pipeline/
├── data/
│   ├── ML.txt
│   ├── python.txt
│   └── excels/
├── notebook/
│   └── document.ipynb
└── README.md

## Data note

This repository does not include private data files.
Before running the notebook, add your own local data under `data/` and `data/excels/`.
Do not commit private files to GitHub.


# OpenRouter LLM Integration

A lightweight, production-ready Python wrapper for interacting with OpenRouter models using the standard OpenAI SDK. This module defaults to OpenRouter's free tier models, making it ideal for cost-efficient development and learning pipelines.

## Features
- **OpenAI SDK Compatible:** Uses the familiar `openai` client structure wrapped with OpenRouter's API endpoints.
- **Cost-Efficient:** Defaults to free-tier model routes (`openrouter/free`).
- **Configurable:** Easy adjustments for model selection, sampling temperature, and token limits.

## Prerequisites

Before running the code, install the official OpenAI Python package:

```bash
pip install openai python-dotenv
```

You also need an API key from OpenRouter. You can get one by signing up at [OpenRouter](https://openrouter.ai/).

## Usage Example

Save your API key securely in a local `.env` file:
```env
OPENROUTER_API_KEY="your_openrouter_api_key_here"
```

Then, initialize and run the wrapper using the following script:

```python
import os
from dotenv import load_dotenv
from openrouter_llm import OpenRouterLLM  # Assumes your class is in openrouter_llm.py

# Load environment variables
load_dotenv()
API_KEY = os.getenv("OPENROUTER_API_KEY")

# 1. Initialize the client (Defaults to free models)
llm = OpenRouterLLM(api_key=API_KEY)

# 2. Generate a response
prompt = "Explain the core concept of a Retrieval-Augmented Generation (RAG) pipeline in two sentences."
response = llm.generate(prompt=prompt, temperature=0.3, max_tokens=200)

print("AI Response:\n", response)
```

## Configuration Options

The `generate` method supports standard inference parameters:
- **`model`**: Change this during initialization to target specific free or paid models (e.g., `google/gemma-2-9b-it:free`).
- **`temperature`**: Controls randomness (lower values mean more deterministic responses).
- **`max_tokens`**: Caps the maximum length of the generated response.
