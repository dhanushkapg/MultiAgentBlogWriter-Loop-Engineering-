# Multi-Agent Blog Writer

Two agents work on a blog post together: one writes, the other reviews. The draft goes back and forth until the reviewer passes it or the revision limit is reached. Built with LangGraph and served through a FastAPI web page.

![Workflow diagram](MultiAgent.png)

## How it works

1. You enter a topic on the web page.
2. The **writer** produces a draft.
3. The **reviewer** checks it against six criteria: relevance, grammar, structure, supporting examples, readability and useful detail. It returns PASS or FAIL with feedback.
4. On FAIL, the writer revises using that feedback. On PASS, or once the limit is hit, the loop ends.
5. The page shows the final draft, the decision, the feedback and the number of drafts.

## Tech stack

Python, LangGraph, LangChain (OpenAI), FastAPI, Jinja2

## Setup

```bash
pip install -r requirement.txt
```

Create a `.env` file:

```
OPENAI_API_KEY=your-key
MODEL=your-openai-model
Max_Revision=3
```

```bash
uvicorn backend:app --reload
```

Then open http://127.0.0.1:8000.

## Files

| File | Purpose |
|---|---|
| `backend.py` | Agents, LangGraph workflow and web routes |
| `templates/index.html` | Web page |
| `requirement.txt` | Dependencies |

## Limitations

A post can still come back marked FAIL if the revision limit is reached first. The reviewer is also an LLM, so check facts before publishing anything.
