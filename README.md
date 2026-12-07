# LeIP

A starting point for a legal document research assistant.

The project currently contains only a Python entry point that reports its status.
Document ingestion, search, AI-generated answers, an HTTP API, and a user interface
are not implemented. There are no third-party runtime dependencies.

## Run

Requires Python 3.13 or later:

```sh
python main.py
```

## Intended workflow

Load documents → retrieve relevant passages → answer with source citations.

Implement and verify this workflow before adding API, UI, or deployment layers.
No accuracy or latency benchmarks have been established.
