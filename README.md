---
title: WinCS FAQ Assistant
emoji: 💬
colorFrom: purple
colorTo: pink
sdk: docker
app_port: 7860
pinned: false
---

# WinCS FAQ Assistant

An AI chat assistant that answers questions about WinCS **only from the society's FAQ**, shows its sources, says "I don't know" instead of guessing, and handles harmful input safely. It was built with Claude Code and run as a 3-sprint Scrum project.

> ℹ️ **Unofficial solo student project**, not affiliated with or endorsed by Women in CS @ TUM.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...      # or: ant auth login
streamlit run app.py
```
Terminal-only: `python -m assistant.core "How can I join WinCS?"`

## Test it
```bash
pytest                         # 20 offline unit tests, no API key needed
python evals/run_evals.py      # the 30-case AI test plan against the live model
```

## What's in the repo
| Path | What |
|---|---|
| `assistant/core.py` | Input screening → BM25 retrieval → grounded Claude answer → status + sources |
| `app.py` | Streamlit chat UI with sources, example questions and 👍/👎 feedback |
| `knowledge_base/` | The FAQ (one `##` heading = one searchable section) |
| `tests/` | Offline unit tests |
| `evals/` | 30 test cases (correct / hallucination / edge / harmful) and the runner |
| `scrum/` | Jira backlog import CSV (4 epics, 25 stories, 67 pts) and the ceremony kit for Miro |
| `docs/confluence/` | 8 Confluence pages ready to paste in |
| `metrics/` | Jira export → velocity / burndown / cycle-time tables, and the Power BI guide with DAX |
| `usability/` | Usability test script, SUS questionnaire and SUS scorer |
| `training/` | One-page user guide and the 3-minute demo script |
| `cv/` | CV entry and interview-story template (fill in with real numbers only) |

---

