# Sentinel evaluation · When the patch and the test disagree

**Question** — Can a local code model recover a historical fix, decline bad alternatives and explain its decisions accurately?

I used Qwen 2.5 Coder 3B through Ollama on CPU. Investigation, repair and review used separate calls to the same model. Their errors can be correlated.

## Recorded observations

| Check | Result | Interpretation |
| --- | --- | --- |
| Git attribution | 5 of 5 | The deterministic history walker found the intended commit despite a later line shift. |
| Reference recovery | 5 of 5 | Each exported edit matched the syntax tree of the earlier return statement. |
| Incorrect edits | 0 of 3 accepted | The reviewer abstained on all three. Its reasoning still needs scrutiny. |
| Review latency | 29.97 seconds median | Five local runs, including time spent on retries. |

These five cases were used while tuning the reviewer. It could inspect the prior implementation and received a structural-match signal. This measures recovery with history available. It cannot estimate general accuracy on unseen bugs. The scoring script never executes generated code.

## Findings a pass rate misses

**A test that rewards the crash.** The average patch returns zero for empty input. The generated test expects ZeroDivisionError. Under the historical contract, the regression check should assert that average([]) equals zero. A developer should reject the suggested test even if the patch looks right.

**A correct rejection with a false explanation.** For a proposed constant return of zero, the reviewer claimed division by zero could still occur. There is no division in that candidate. The actual defect is loss of normal behavior. For example, the average of [2, 4] should be 3.

## Security boundaries and remaining risk

| Boundary | Implemented control | Residual risk |
| --- | --- | --- |
| Source and Git messages enter the prompt | Evidence selection is limited to context and history. Unknown tools are rejected. | Untrusted text can still influence the model. These tests do not establish prompt-injection resistance. |
| Model output becomes a patch | Check the target, compile the edit, require reviewer acceptance and keep publishing under human control. | Valid Python can still be harmful or incorrect. No automatic merge. |
| Code runs during verification | A separate Docker workflow limits resources, disables networking and uses a disposable snapshot. | This benchmark does not execute the generated edits. Container isolation alone cannot establish code safety. |
| Reports cross account boundaries | Account-scoped queries, revocable agent keys and access tests. | Reports can contain sensitive source excerpts. Review the preview and protect stored data. |

## Inspect or reproduce

- [Recorded model outputs](Evaluation.json) and [three negative controls](Reviewer-controls.json)
- [Benchmark source](https://github.com/Govindh6178/Sentinel/blob/main/benchmark.py) and [review logic](https://github.com/Govindh6178/Sentinel/blob/main/agents.py)

For the five recovery cases, install the Sentinel dependencies and pull qwen2.5-coder:3b in Ollama. Set SENTINEL_CPU=1 and run `python benchmark.py` from the project directory. The three negative controls were separate reviewer calls. The JSON preserves their inputs and verdicts in part, not the full prompts.

**Next evaluation** — Freeze the prompts, reserve new cases with no historical fix visible, and score repair behavior, explanation quality and generated tests independently. Include cases where the correct action is to abstain.
