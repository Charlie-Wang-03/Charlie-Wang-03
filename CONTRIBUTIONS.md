# Open-source contributions

[English profile](README.md) · [中文主页](README.zh-CN.md)

## Merged contributions

### LEAN-CHINA-LAW and LeanLawBench

I contributed to the runtime and evaluation tools for agents that propose statements and use Lean to check them.

- **Recovery** — Record each attempt, proposal, and verdict separately. After an interruption, the agent can reuse a saved answer and replay the run without calling the model. [#1919](https://github.com/lean-cn-law/lean-cn-law/pull/1919)
- **Evaluation** — Give local agents the same task inputs, run them in parallel with separate checkpoints, and compare two runs by task even when early stops change the call order. [#2197](https://github.com/lean-cn-law/lean-cn-law/pull/2197) · [#2640](https://github.com/lean-cn-law/lean-cn-law/pull/2640)
- **Incremental verification** — Track the Lean modules each task imports. Recheck affected proposals when dependencies change and compare cached verdicts with a full run. [#2246](https://github.com/lean-cn-law/lean-cn-law/pull/2246)
- **Counterexample search** — Generate regression theorems that distinguish a rule from a modified version, then use Lean feedback to refine model proposals. [#1891](https://github.com/lean-cn-law/lean-cn-law/pull/1891) · [#1915](https://github.com/lean-cn-law/lean-cn-law/pull/1915)

**How I checked the cache.** Across three fixed revision pairs on six tasks, the verifier reused 120 of 132 results. All 120 matched an uncached run. A [community member independently repeated one comparison](https://github.com/lean-cn-law/lean-cn-law/pull/2246#issuecomment-7803294548) and confirmed that all 15 verdicts agreed, including 12 cache hits.

### Agent infrastructure and scientific software

| Project | What changed | Merged PRs |
| :--- | :--- | :--- |
| OpenHands SDK | A typed adapter normalizes model usage across two APIs before metrics, traces, and logs consume it. | [#5029](https://github.com/OpenHands/software-agent-sdk/pull/5029) |
| Harbor | Separate timeout errors identify whether an evaluation stalled during environment startup or verifier execution. | [#3491](https://github.com/harbor-framework/harbor/pull/3491) |
| AIHOT | A transaction keeps grouping results and model receipts consistent. Translation retries can request a fresh answer if the previous response contained no usable translation. | [#161](https://github.com/KKKKhazix/AIHOT/pull/161) · [#203](https://github.com/KKKKhazix/AIHOT/pull/203) |
| Creative-Intelligence | Resume checks flag duplicate research objects and missing or altered result archives. | [#7](https://github.com/DeepMathLLM/Creative-Intelligence/pull/7) |
| Lean4Terms | CI reuses a verified replay when inputs and environment match, and reruns it when the evidence is incomplete. | [#12](https://github.com/lean-cn-law/lean4terms/pull/12) |

## Proposals under review

Status as of 20 December 2026. Each link shows the current review status.

- **Moonshine** — Journal tool calls before dispatch and stop further execution if the last outcome is uncertain after a crash. [Open #4](https://github.com/DeepMathLLM/Moonshine/pull/4)
- **Creative-Intelligence** — Protect the last accepted checkpoint when an agent turn is interrupted. [Open #8](https://github.com/DeepMathLLM/Creative-Intelligence/pull/8)
- **OpenHands SDK** — Roll back partially initialized resources when deferred initialization fails. [Draft #4992](https://github.com/OpenHands/software-agent-sdk/pull/4992)
- **LEAN-CHINA-LAW** — Compare rerun plans based on declaration and proof dependencies against full Lean builds. [Draft #2647](https://github.com/lean-cn-law/lean-cn-law/pull/2647)

## Technical report

**OpenAI Codex** — I reproduced a Windows startup failure on an isolated database copy, checked SQLite recovery, and shared the diagnostics and recovery steps in [issue #13971](https://github.com/openai/codex/issues/13971#issuecomment-7197099123).
