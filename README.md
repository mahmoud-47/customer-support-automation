# Customer support automation

AI customer support for Harbor & Pine: a poller reads a Gmail inbox, a Pydantic AI pipeline
answers from a Supabase knowledge base, and Python decides whether to reply or escalate.

Built following https://learn.datalumina.com/docs/customer-support-automation (backend and AI only).

```
uv run fastapi dev app/main.py                        # API on :8000/health
uv run watchfiles "python -m app.poller" app .env     # poller
uv run python -m evals.run_evals                      # evals
```
