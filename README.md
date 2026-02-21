# Agent Repository Overview

This repository is a collection of AI-agent experiments and starter assets.

## What is in this repo

### 1) `First_agent_template/`
A runnable **smolagents + Gradio** starter project that includes:
- a code-capable agent (`app.py`)
- a Gradio chat UI (`Gradio_UI.py`)
- custom tools in `tools/` (calculator, summarizer, webpage visitor, web search, final answer)
- prompt templates (`prompts.yaml`)
- Python dependencies (`requirements.txt`)

This is the main executable project in the repository.

### 2) Notebooks
- `dummy_agent_library.ipynb`
- `mail_sorting.ipynb`

These appear to be exploratory notebook workflows for agent behavior experimentation.

### 3) Security policy
- `SECURITY.md`

Contains the project security reporting policy.

---

## Quick start (First Agent Template)

From the repo root:

```bash
cd First_agent_template
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Then open the Gradio URL shown in your terminal.

---

## Notes after reviewing the codebase

- `First_agent_template/app.py` wires a `CodeAgent` with local tools (`calculator`, `summarizer`, `final_answer`) and launches `GradioUI`.
- The model is configured through `HfApiModel`, currently targeting `Qwen/Qwen2.5-Coder-32B-Instruct`.
- If you want this repo to be easier for collaborators to understand, the next high-impact step would be adding short READMEs for each notebook describing purpose, inputs, and expected outputs.
