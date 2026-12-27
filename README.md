# Govindh · AI security & model evaluation

I build Python tools to study how AI agents make decisions, where their explanations fail, and which actions should require human approval.

## Can a model suggest the right fix and still write the wrong test?

In [Sentinel](https://github.com/Govindh6178/Sentinel), a local model restored a guard that made `average([])` return zero. Its proposed test still expected a division error. **The patch matched the reference. The test contradicted it.**

[Read my evaluation](https://github.com/Govindh6178/Govindh6178/blob/main/EVALUATION.md) · [Inspect the agent logic](https://github.com/Govindh6178/Sentinel/blob/main/agents.py) · [View CI runs](https://github.com/Govindh6178/Sentinel/actions)

| What I evaluate | Evidence |
| --- | --- |
| **Model behavior** | [Five synthetic regressions](https://github.com/Govindh6178/Sentinel/blob/main/benchmark.py) scored against historical Python statements, plus three deliberately incorrect edits. |
| **Agent permissions** | [Tests for unrecognized tools, invalid edits and reviewer vetoes](https://github.com/Govindh6178/Sentinel/blob/main/test_agents.py). The model has no shell or GitHub write tool. |
| **Account isolation** | [Tests for cross-account access, revoked credentials and duplicate submissions](https://github.com/Govindh6178/Sentinel/blob/main/test_cloud.py). |

**Try Sentinel in one minute** · [Open the browser inspector](https://huggingface.co/spaces/Go78/Sentinel). Compare **Billing** with **Line shift**. One changes the failing expression and the other only moves it. The browser tool compares code locally. The [full application](https://github.com/Govindh6178/Sentinel#investigation-loop) adds model review and Git history.

## Other work

- [Indian AI Policy Assistant](https://github.com/Govindh6178/indian-ai-policy-rag) — Ask questions about Indian AI policy documents using retrieval-augmented generation.
- [AI Pipeline Builder](https://github.com/Govindh6178/ai-pipeline-builder) — Design visual workflows and check for cycles with React Flow and FastAPI.

I’m especially interested in evaluating models on unfamiliar cases and checking whether their explanations support their decisions.
