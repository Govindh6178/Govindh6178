# Hi, I’m Govindh

I build developer tools and applied AI systems in Python. I’m interested in a practical question — how can a developer check whether an AI suggestion is right?

## [Sentinel](https://github.com/Govindh6178/Sentinel) · Investigating Python crashes

A service crashes after a release. The newest commit only added a comment. Which change should you investigate?

Sentinel follows the failing line back through Git history. A local model can propose a repair and review it in a separate pass. The developer decides what to test and publish.

**[Try the browser inspector](https://huggingface.co/spaces/Go78/Sentinel)** · [Read the source](https://github.com/Govindh6178/Sentinel/blob/main/engine.py) · [See CI results](https://github.com/Govindh6178/Sentinel/actions)

> **One-minute trial** — Start with Billing and look for the missing zero check. Then select Line shift. The same statement moved, so the inspector points you toward earlier history. Both examples run in your browser.

The [full local app](https://github.com/Govindh6178/Sentinel#first-run-on-windows) adds Git history, Ollama review, incident tracking and isolated patch tests. The [benchmark](https://github.com/Govindh6178/Sentinel/blob/main/benchmark.py) compares proposed repairs with prior code on five synthetic regressions.

## Other projects

| Project | What you can do |
| --- | --- |
| [AI Pipeline Builder](https://github.com/Govindh6178/ai-pipeline-builder) | Connect inputs, text, models and outputs in a visual editor. React Flow and FastAPI help check for cycles. |
| [Indian AI Policy Assistant](https://github.com/Govindh6178/indian-ai-policy-rag) | Ask plain-English questions about India’s AI policy documents using retrieval-augmented generation. |
