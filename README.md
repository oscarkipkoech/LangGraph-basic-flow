# LangGraph Basic Flow

A small collection of Jupyter notebooks that demonstrate core **LangGraph** concepts, from a simple single-node graph to sequential flows, multiple inputs, conditional routing, and a basic automated guessing workflow.

## What's Included

This repository currently contains the following notebooks:

| Notebook | Purpose |
| --- | --- |
| `Hello_World.ipynb` | Minimal LangGraph example showing how to define state, add a node, compile a graph, and invoke it. |
| `Sequential_Agent.ipynb` | Demonstrates a multi-step sequential workflow where nodes run in order and progressively update shared state. |
| `Multiple_Input.ipynb` | Shows how to pass multiple values into a graph and compute a result from a selected operation. |
| `Conditional_Edges.ipynb` | Demonstrates conditional routing with `START`, `END`, and branch selection based on state. |
| `automatic_higher_lower.ipynb` | A small higher/lower style agent that updates bounds and guesses through a graph-driven workflow. |

## Prerequisites

- Python **3.10+**
- Jupyter Notebook or JupyterLab
- `pip` for installing dependencies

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
pip install langgraph jupyter ipykernel
```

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

## Learnt

- How to define a shared state with `TypedDict`
- How to create nodes with `StateGraph`
- How to connect nodes into sequential flows
- How to use conditional edges for routing
- How to invoke a compiled graph with input state
- How to visualize a graph inside a notebook

