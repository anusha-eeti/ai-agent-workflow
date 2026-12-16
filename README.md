# ai-agent-workflow

A clean portfolio demo of a LangGraph AI agent workflow with tool use and evaluation. This is a demo project and contains no employer or proprietary code.

## Architecture

1. A planner node breaks a user request into steps.
2. LangGraph routes each step to the right tool node, such as search, calculation, or data lookup.
3. Tool results return to the agent state for the next decision.
4. A reviewer node checks the draft answer before it is returned.
5. Evaluation runs sample tasks and scores task success, tool choice, and answer quality.

## Features

- Multi-step agent workflow modeled as a LangGraph state graph
- Tool use with explicit inputs and outputs
- State tracking across planning, execution, and review
- Evaluation harness for sample tasks and regression checks
- Guardrails for stopping, retrying, and asking for clarification

## Tech Stack

- Python
- LangGraph
- LangChain
- LLMs and AI Agents
- FastAPI for serving the workflow

## How to Run

- Create a virtual environment: `python -m venv .venv`
- Activate it and install dependencies: `pip install -r requirements.txt`
- Start the API: `uvicorn app.main:app --reload`
- Send a task to the workflow endpoint and inspect the step trace and evaluation output.
