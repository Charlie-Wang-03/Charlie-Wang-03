# 👋 Yichuan Wang

## Agent 基础设施 × 科学机器学习

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=58A6FF&center=true&vCenter=true&width=720&lines=Agent+Infrastructure+%26+Reliability;Neural+Operators+%26+Scientific+ML;Reproducible+Evaluation;Open-source+Engineering" alt="Agent 基础设施与可靠性、神经算子与科学机器学习、可复现评测、开源工程" />
</p>

复旦大学 · 应用数学硕士研究生

[English](README.md) · **简体中文**

---

## 👨‍💻 关于我

我研究如何用神经算子求解偏微分方程（PDE），尤其关注物理参数或计算网格发生变化时，模型的预测还能有多可靠。

我也为 AI Agent 开发基础设施和调试工具，关注长任务中断后如何安全恢复、如何追踪模型调用，以及其他人能否独立复验一次评测。

---

## 🤝 代表性开源贡献

- **OpenHands SDK**　我用统一的类型适配器处理两种模型接口的 token 用量，让监控指标、调用链和日志使用一致的计数。[#5029](https://github.com/OpenHands/software-agent-sdk/pull/5029)
- **Harbor**　我修正了超时错误的归类，让评测报告能区分验证环境启动超时与验证器执行超时，并为两个阶段补充回归测试。[#3491](https://github.com/harbor-framework/harbor/pull/3491)
- **LEAN-CHINA-LAW**　我为 Agent 加入断点恢复和离线复验，并根据 Lean 模块依赖判断代码变更后哪些任务需要重跑。[#1919](https://github.com/lean-cn-law/lean-cn-law/pull/1919) · [#2246](https://github.com/lean-cn-law/lean-cn-law/pull/2246)
- **AIHOT**　我让事件归组结果和模型调用回执在同一事务中提交。故障注入测试确认，重试时可以复用已保存的回复。[#161](https://github.com/KKKKhazix/AIHOT/pull/161)
- **Creative-Intelligence**　我为数学探索任务添加恢复检查，继续运行前先排查重名对象及缺失或被修改的归档。[#7](https://github.com/DeepMathLLM/Creative-Intelligence/pull/7)

[查看已合并的改动、待审提案与技术报告](CONTRIBUTIONS.md)

---

## 🚀 代表项目

<table>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/dsh-sightline">Sightline</a></h3>
  <p><strong>编程 Agent 加载了哪些指令？</strong></p>
  <p>在同一目录下，查看 DeepSeek Harness 实际加载了哪些指令文件，并对照 Codex 和 Claude Code 按各自规则预计会加载的文件。</p>
  <p><code>TypeScript</code> · <code>编程 Agent</code> · <code>诊断工具</code></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/lean-cn-law/lean4terms">Lean4Terms</a></h3>
  <p><strong>哪些事实会改变协议争议的判断？</strong></p>
  <p>我将平台条款的不同解释分别建模，用 Z3 搜索反例，再用 Lean 4 检验证明。</p>
  <p><code>Lean 4</code> · <code>Z3</code> · <code>Python</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/lean-cn-law/lean-cn-law/pull/2197">LeanLawBench</a> · 上游贡献</h3>
  <p><strong>让科研 Agent 的评测过程可复验。</strong></p>
  <p>我为项目补充了任务规范和本地 Agent 并行调度，支持离线重放运行记录，并用 Lean 复核判定。</p>
  <p><code>Python</code> · <code>Lean 4</code> · <code>Agent 评测</code></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/ai4math-chronicle">AI4Math Chronicle</a></h3>
  <p><strong>用双语时间线梳理 AI 数学研究的关键进展。</strong></p>
  <p>每个条目都列出原始资料，标明独立来源对事件描述的佐证程度。</p>
  <p><code>AI4Math</code> · <code>开放数据</code> · <code>Astro</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/agentic-simulation-lab">Agentic Simulation Lab</a></h3>
  <p><strong>用物理判据检验 Agent 编排的仿真结果。</strong></p>
  <p>Agent 调度 Ansys 求解，并按物理判据检查输出。公开目录收录了 11 个领域的 134 个案例。</p>
  <p><code>Python</code> · <code>Ansys</code> · <code>科学计算</code></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/Charlie-Wang-03/ai4math-radar">AI4Math Radar</a></h3>
  <p><strong>持续追踪 AI 数学研究动态。</strong></p>
  <p>我基于 AIHOT 独立维护这一项目，将同一成果的多篇报道归组，附上原始来源，并发布到静态站点。</p>
  <p><code>TypeScript</code> · <code>AI4Math</code> · <code>科研工具</code></p>
</td>
</tr>
</table>

---

## 🔬 科学研究

**神经算子与科学机器学习** · 我关注神经算子在什么条件下失效，以及如何设计实验来定位原因。

- **泛化与鲁棒性**　研究参数外推、分辨率变化和观测噪声如何影响预测，以及误差如何在多步预测中累积。
- **评测方法**　关注如何在相近的计算预算下比较模型，并让实验条件与数值误差可复核。
- **物理系统**　探索算子学习在动力系统状态估计与控制中的应用。

---

## 🛠️ 工程与科研工具

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

| 方向 | 工具与实践 |
| :--- | :--- |
| Agent 基础设施 | 任务调度、断点恢复、调用追踪、评测重放 |
| 科学计算 | PyTorch、神经算子、PDE 数值方法 |
| 工程与数据 | Python、TypeScript、GitHub Actions、PostgreSQL、SQLite |
| 形式化验证 | Lean 4、Z3、反例搜索 |

---

## 🎓 学术主页

[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0009-3807-6901)
[![OpenReview](https://img.shields.io/badge/OpenReview-8C1B13?style=for-the-badge)](https://openreview.net/profile?id=~Yichuan_Wang7)

---

## 📫 联系方式

欢迎围绕 AI 基础设施、科学机器学习与开源软件开展科研合作和工程交流。

[![Email](https://img.shields.io/badge/Email-yichuancharliewang%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yichuancharliewang@gmail.com)
