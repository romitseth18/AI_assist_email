# InboxPilot — AI-Assisted Email Triage & Follow-Up

A portfolio-ready, browser-based demonstration of an approval-first email assistant.

## What it demonstrates
- Inbox triage with priority and response-needed labels
- Identification of overdue or unanswered threads
- Exclusion of newsletters, routine notifications, informational offers, and already-answered conversations
- Concise thread summaries and editable, context-aware reply suggestions
- Local approve/reject review markers and copy-to-clipboard
- Explicit human-in-the-loop control

## Important scope and safety
This is a **demo prototype with synthetic sample email data**. It does not connect to Gmail, call an AI model, save Gmail drafts, or send messages. The "Approve draft" button only marks the sample reply as approved locally; it never sends or saves anything. Do not describe this prototype as a live Gmail integration.

## Run locally
No dependencies or API keys are required.

1. Unzip the project.
2. Open `index.html` in a modern browser.

Optional local web server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Project structure

```text
handshake_ai_email_assistant/
├── index.html
├── README.md
├── PROJECT_DESCRIPTION.txt
└── HANDSHAKE_SUBMISSION.md
```

## Suggested next steps for a production version
1. Add a backend with secure OAuth 2.0 Gmail authorization and least-privilege scopes.
2. Retrieve message/thread metadata and classify only within an explicitly selected lookback window.
3. Use an LLM to produce structured summaries and draft suggestions, with confidence and evidence.
4. Add robust sent-message detection, thread-state handling, and duplicate suppression.
5. Keep sending disabled by default. If ever implemented, require a separate explicit user action and clear confirmation.
6. Add data minimization, retention controls, audit logs, tests, and secret management.

## Technical design
- Front end: semantic HTML, CSS, vanilla JavaScript
- Data: local JavaScript sample array
- State: in-memory only; refresh resets decisions
- Browser APIs: Clipboard API (optional)
