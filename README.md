# LangGraph Basic Flow

A small collection of **LangGraph** learning examples, including Jupyter notebooks for core graph patterns and a simple command-line agent bot.

## What's Included

This repository currently contains the following examples:

| File | Purpose |
| --- | --- |
| `Hello_World.ipynb` | Minimal LangGraph example showing how to define state, add a node, compile a graph, and invoke it. |
| `Sequential_Agent.ipynb` | Demonstrates a multi-step sequential workflow where nodes run in order and progressively update shared state. |
| `Multiple_Input.ipynb` | Shows how to pass multiple values into a graph and compute a result from a selected operation. |
| `Conditional_Edges.ipynb` | Demonstrates conditional routing with `START`, `END`, and branch selection based on state. |
| `automatic_higher_lower.ipynb` | A small higher/lower style agent that updates bounds and guesses through a graph-driven workflow. |
| `Agent_bot.py` | A simple CLI bot built with LangGraph, `ChatOpenAI`, and environment variables loaded from `.env`. |

## Prerequisites

- Python **3.10+**
- Jupyter Notebook or JupyterLab
- `pip` for installing dependencies
- An **OpenAI API key** for running `Agent_bot.py`

## Installation

Create and activate a virtual environment.

**Windows (PowerShell)**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install langgraph langchain-openai langchain-core python-dotenv jupyter ipykernel
```

## Environment Setup

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_api_key_here
```

## Running the Agent Bot

Run the CLI bot with:

```bash
python Agent_bot.py
```

Type `exit` to stop the bot.

## Running the Notebooks

Start Jupyter:

```bash
jupyter notebook
```

Then open any notebook from the browser UI and run the cells in order.

If you prefer JupyterLab:

```bash
jupyter lab
```

## What You Learn

- How to define a shared state with `TypedDict`
- How to create nodes with `StateGraph`
- How to connect nodes into sequential flows
- How to use conditional edges for routing
- How to invoke a compiled graph with input state
- How to visualize a graph inside a notebook
- How to build a simple LangGraph-powered CLI bot

