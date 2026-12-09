# AI Interview Rescheduling Assistant

A recruiting operations prototype that recovers interview panels after scheduling disruptions while protecting the candidate's original interview slot. It combines a deterministic constraint engine with optional local AI-assisted candidate communication. No live calendar or applicant data is used.

![Dashboard preview](docs/dashboard.png)

## Run locally

Requirements: Python 3.10+ and a modern browser. No pip dependencies, API key or account required for the default demo.

```bash
python3 app.py
```

Open **http://127.0.0.1:8000**. Use `python3 app.py --port 8080` to change the port.

## What it demonstrates

- Five synthetic scenarios: a single absence, simultaneous absences, no feasible coverage, an intact panel, and a conflicting calendar event.
- Hard constraints: retain the candidate's original start/end; respect panel role qualifications, interviewer availability and calendar conflicts; prevent one person from covering multiple roles.
- Rank up to three feasible panels by fewest changes, then lowest total workload, then interviewer ID for deterministic ties.
- Escalate to a recruiter if no panel fits; never silently move a candidate.
- Draft candidate and coordinator messages, show the source of draft wording, and allow editable review before local text export. No actual email or calendar action is taken.

## Optional local AI

The default uses deterministic message templates. To test actual language-model drafting, install [Ollama](https://ollama.com/), start its local service, and download a local model (example: `ollama pull llama3.2`). Then start the app:

```bash
OLLAMA_MODEL=llama3.2 python3 app.py
```

On PowerShell: `$env:OLLAMA_MODEL='llama3.2'; python app.py`.

Select **Use optional local AI** before running a disrupted scenario. The app calls the loopback Ollama chat endpoint with a generic prompt and placeholders only, then inserts candidate/time details locally. The model cannot select a panel, alter a time, or send email. If the model is unavailable or returns malformed content, the app falls back to a template. All output requires review, including checking for hallucinated or misleading language. Use a downloaded local model rather than a cloud-backed model. [Ollama API documentation](https://docs.ollama.com/api/chat).

## Architecture

```text
Browser UI → POST /api/recover → scheduler.py → ranked plans / conflicts
                                  ↓
                             drafting.py → optional Ollama or templates
                                  ↓
                            editable drafts → human review → local export
```

| File | Purpose |
|---|---|
| `app.py` | Loopback-only HTTP server and JSON endpoints |
| `scheduler.py` | Time parsing, eligibility checks, ranked panel search, templates |
| `drafting.py` | Optional model integration and fallback |
| `data/scenarios.json` | Five synthetic test scenarios; editable in browser |
| `static/` | Responsive HTML/CSS/JS interface |
| `tests/` | Regression tests |

### API

- `GET /api/scenarios`: sample scenarios.
- `POST /api/recover`: JSON object with `scenario` and optional boolean `use_ai`. Returns original interview, proposed panels, conflict flags, drafts and mode. Invalid inputs return HTTP 400.

Busy intervals must exclude the original interview itself. Times must include an explicit UTC offset; availability must cover the whole slot. Intervals are half-open, so a meeting ending at the candidate's start is not a conflict. For the small demo, search is bounded to 500,000 potential combinations. The reviewer must confirm the source calendar is still current.

## Tests

```bash
python3 -m unittest discover -s tests -v
```

CI is configured for Python 3.10 and 3.12. See [validation notes](docs/validation.md) for the checks performed when building this prototype.

## Limitations and next steps

This is a local portfolio prototype, not a production scheduling platform. It does not connect to Google Calendar, Outlook, an ATS, or email. It does not persist edits, reserve time, support concurrent recruiter approvals, or authenticate users. All examples are fictional. Model generation needs a separately installed model; its live output has not been validated here. A production version would need calendar synchronization, RBAC, audit logs, privacy review, rate limiting, time-zone display improvements, real approval workflows, and broader scheduling/evaluation coverage.
