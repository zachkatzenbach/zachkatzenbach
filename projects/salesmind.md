# SalesMind

SalesMind is a full-stack lead tracker with a Kanban board and an outreach drafting workflow. It uses a language model through Ollama to draft an email from lead details and a configurable prompt.

## Demo

![SalesMind approval queue with a synthetic lead and an editable outreach draft](images/salesmind-approvals.png)

The local demo uses a fictional lead and a preloaded draft.

## How it works

```mermaid
flowchart LR
    A[React lead board] --> B[Express API]
    B --> C[(PostgreSQL)]
    B --> D[Ollama]
    D --> B
    B --> E[Draft review]
    E --> F[Approved email]
```

- **Human review.** Drafts are stored for an admin to edit, reject, or approve and send.
- **Failure handling.** Generation requests have timeouts and bounded retries. The app records failures so an admin can see when a draft needs attention.
- **Live updates.** The lead board receives status changes over server-sent events and reconnects with backoff.

I built the React and TypeScript frontend and the Node.js backend, used PostgreSQL for persistence, and packaged the app with Docker Compose.

[Back to profile](../README.md)
