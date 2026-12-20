# 👋 Yichuan Wang

## Agent Infrastructure × Scientific Machine Learning

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=58A6FF&center=true&vCenter=true&width=720&lines=Agent+Infrastructure+%26+Reliability;Neural+Operators+%26+Scientific+ML;Reproducible+Evaluation;Open-source+Engineering" alt="Agent infrastructure and reliability, neural operators and scientific ML, reproducible evaluation, open-source engineering" />
</p>

M.S. student in Applied Mathematics · Fudan University

**English** · [简体中文](README.zh-CN.md)

---

## 👨‍💻 About

I study neural operators for partial differential equations (PDEs) at Fudan University. I’m interested in how reliably these models predict solutions when physical parameters or computational grids change.

I also build infrastructure and debugging tools for AI agents. My work focuses on recovering interrupted runs, tracing model calls, and making evaluations reproducible.

---

## 🤝 Selected Open-source Contributions

- **OpenHands SDK** — I normalized token counts from two model APIs so metrics, traces, and logs agree on usage. [#5029](https://github.com/OpenHands/software-agent-sdk/pull/5029)
- **Harbor** — I separated environment startup timeouts from verifier execution timeouts in evaluation reports and added regression tests for both phases. [#3491](https://github.com/harbor-framework/harbor/pull/3491)
- **LEAN-CHINA-LAW** — I added checkpoint recovery and offline replay for agents, then used Lean module dependencies to decide which tasks to rerun after a change. [#1919](https://github.com/lean-cn-law/lean-cn-law/pull/1919) · [#2246](https://github.com/lean-cn-law/lean-cn-law/pull/2246)
- **AIHOT** — I made event grouping and model call receipts commit together. Fault injection confirmed that retries reused the saved response. [#161](https://github.com/KKKKhazix/AIHOT/pull/161)
- **Creative-Intelligence** — I added checks for duplicate names and missing or altered archives before mathematical discovery runs resume. [#7](https://github.com/DeepMathLLM/Creative-Intelligence/pull/7)

[Explore merged changes, proposals, and technical reports](CONTRIBUTIONS.md)

---

## 🚀 Selected Projects

<table>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/dsh-sightline">Sightline</a></h3>
  <p><strong>Which instructions did a coding agent load?</strong></p>
  <p>Compare the files DeepSeek Harness actually loaded with those Codex and Claude Code are predicted to load in the same directory.</p>
  <p><code>TypeScript</code> · <code>Coding Agents</code> · <code>Diagnostics</code></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/lean-cn-law/lean4terms">Lean4Terms</a></h3>
  <p><strong>Which facts change the outcome of a contract dispute?</strong></p>
  <p>I model competing interpretations of platform rules, search for counterexamples with Z3, and check the reasoning in Lean 4.</p>
  <p><code>Lean 4</code> · <code>Z3</code> · <code>Python</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/lean-cn-law/lean-cn-law/pull/2197">LeanLawBench</a> · Upstream Contribution</h3>
  <p><strong>Reproducible evaluation for research agents.</strong></p>
  <p>I added task specifications, parallel execution of local agents, and offline checks of recorded runs against Lean verdicts.</p>
  <p><code>Python</code> · <code>Lean 4</code> · <code>Agent Evaluation</code></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/ai4math-chronicle">AI4Math Chronicle</a></h3>
  <p><strong>A bilingual timeline of milestones in mathematical AI.</strong></p>
  <p>Follow each milestone back to its primary sources and see how far independent accounts corroborate the event.</p>
  <p><code>AI4Math</code> · <code>Open Data</code> · <code>Astro</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/agentic-simulation-lab">Agentic Simulation Lab</a></h3>
  <p><strong>Physics checks for agent-run simulations.</strong></p>
  <p>Agents run Ansys workflows and check solver output against physical criteria. The catalog covers 134 cases across 11 domains.</p>
  <p><code>Python</code> · <code>Ansys</code> · <code>Scientific Computing</code></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/ai4math-radar">AI4Math Radar</a></h3>
  <p><strong>A curated feed of new research in mathematical AI.</strong></p>
  <p>I adapted AIHOT to group reports about the same result, link them to primary sources, and publish a static research feed.</p>
  <p><code>TypeScript</code> · <code>AI4Math</code> · <code>Research Tools</code></p>
</td>
</tr>
</table>

---

## 🔬 Research

**Neural operators and scientific machine learning** · When do learned solution operators fail, and how can we isolate the cause?

- **Generalization and robustness** — I study how parameter extrapolation, resolution changes, and noisy observations affect predictions and how errors accumulate over long rollouts.
- **Evaluation** — I work on reproducible comparisons of numerical errors across models under comparable compute budgets.
- **Physical systems** — I’m exploring operator learning for state estimation and control in dynamical systems.

---

## 🛠️ Engineering & Research Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

| Area | Tools and practices |
| :--- | :--- |
| Agent infrastructure | Task scheduling, checkpoint recovery, tracing, evaluation replay |
| Scientific computing | PyTorch, neural operators, numerical methods for PDEs |
| Engineering and data | Python, TypeScript, GitHub Actions, PostgreSQL, SQLite |
| Formal verification | Lean 4, Z3, counterexample search |

---

## 🎓 Academic Profiles

[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0009-3807-6901)
[![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=for-the-badge)](https://openreview.net/profile?id=~Yichuan_Wang7)

---

## 📫 Connect

Open to research collaborations, open-source contributions, and engineering opportunities in AI infrastructure and scientific machine learning.

[![Email](https://img.shields.io/badge/Email-yichuancharliewang%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yichuancharliewang@gmail.com)
