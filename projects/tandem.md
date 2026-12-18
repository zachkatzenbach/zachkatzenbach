# Tandem

Tandem is a shared budgeting app for two people. Users can import transactions, review suggested categories, split expenses, and see weekly spending summaries.

## Demo

![Tandem transaction review with a synthetic café purchase](images/tandem-review.png)

The local demo uses synthetic transactions. The review screen can split a purchase, remember a merchant rule, or save a one-time category decision.

## How it works

```mermaid
flowchart LR
    A[Transaction import] --> B[FastAPI backend]
    B --> C[(SQLite)]
    C --> D[Rules and category suggestions]
    D --> E[Review in React]
    E --> F[Approved categories]
    F --> G[Weekly reports]
```

- **Import and review.** Imports keep source records separate from user decisions. A preview gives users a chance to confirm what will be imported, and retries preserve legitimate duplicate-looking purchases.
- **Category suggestions.** Explicit merchant rules and approved examples take precedence. A model can suggest a category, abstain, or leave the decision for review. Users approve changes.
- **Testing.** The Python suite covers import replay, concurrent changes between preview and confirmation, and category corrections. Browser tests cover the import and review flows.

## Model evaluation

I evaluated the category suggestion policy on synthetic merchant descriptions. After revising when the model should abstain, the next run matched the expected policy on all 21 regression examples and all 10 held-out examples. I fixed the held-out expectations before running the evaluation. The sample measures behavior on those specific examples, including cases where abstaining is the right answer.

[Back to profile](../README.md)
