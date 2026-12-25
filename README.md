<p align="center">
  <img src="assets/profile-banner.svg" width="100%" alt="Loading — AI Agent Systems & Quantitative Research" />
</p>

<p align="center">
  <a href="mailto:l2757429060@gmail.com"><img src="https://img.shields.io/badge/Email-l2757429060@gmail.com-0B1220?style=flat-square&logo=gmail&logoColor=EA4335&labelColor=111827" alt="Email" /></a>
  <a href="https://github.com/l2757429060-hub"><img src="https://img.shields.io/badge/GitHub-l2757429060--hub-0B1220?style=flat-square&logo=github&logoColor=white&labelColor=111827" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/Focus-Agent%20Systems%20%C3%97%20Quant-0B1220?style=flat-square&labelColor=111827&color=5EEAD4" alt="Focus" />
</p>

---

## 01 / 关于 · ABOUT

把 AI Agent、量化研究与自动化工具，做成**可审计、可复现、可交接**的工程系统。

我关注的不只是「模型能不能跑」，而是：**上下文被压缩、进程被重启、任务在多个 Agent 之间交接之后，系统是否仍然可靠。** 这决定了演示能不能变成工具，也决定了研究能不能变成证据。

如果要用一个画面概括这里在做的事：**让代码长出形状。**

<p align="center">
  <img src="assets/code-whale.gif" width="100%" alt="Code Whale — 代码鲸跃：由源码文字显形的鲸鱼轮廓，137 帧循环动画" />
</p>

<p align="center">
  <sub><code>CODE WHALE</code> · 137 frames · 24 fps · 5.7s loop · silhouette rendered from source-code typography</sub>
</p>

---

## 02 / 关注方向 · FOCUS

| AI Agent Engineering | Quantitative Research | Automation & Interfaces |
| :--- | :--- | :--- |
| 多 Agent 任务队列、持久租约、交接胶囊、双流审计、跨进程仓库锁与 push guard；让协作在进程边界不断裂。 | A 股八阶段选股流水线、原版 0AMV 择时、事件回测与独立 `oos_eval` 样本外评测；用数据门禁和成本纪律约束结论。 | 把 CLI、大模型与真实通讯入口接成稳定工作流：双向消息、图片、会话续接、轻量任务分流。 |

---

## 03 / 精选项目 · SELECTED WORK

### 01 · [zhixing-quant](https://github.com/l2757429060-hub/zhixing-quant) · 知行量化

**A 股量化选股与策略研究系统。** 把「选股 → 择时 → 回测 → 样本外验证」做成一条可复现的研究流水线。

- **Pipeline** — `DataLoad → Indicator → Strategy → Pattern → Signal → AIReview → Score → Output` 八阶段编排，单阶段失败留痕不阻断整轮。
- **Discipline** — 原版 0AMV 择时、事件驱动回测、独立 `oos_eval` 样本外评测，以及数据质量与前置门禁。
- **Engineering** — 三通道日志、统一 `run_id`、研究归档与可追溯的实验记录。

<p>
  <a href="https://pypi.org/project/zhixing-quant/"><img src="https://img.shields.io/badge/PyPI-zhixing--quant-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="MIT" />
  <img src="https://img.shields.io/badge/Research%20Use%20Only-64748B?style=flat-square" alt="Research use only" />
</p>

> 仅供研究与学习，不构成任何投资建议，不承诺任何收益。

---

### 02 · [shift-handover](https://github.com/l2757429060-hub/shift-handover)

**Run agent teams as shifts, not one-off sessions.** 让 Agent 在上下文重置与进程重启之后，仍能可靠接班。

- **Durable queue** — SQLite 任务队列，`BEGIN IMMEDIATE` 原子认领、租约过期回收，任务尝试次数在认领时递增。
- **Handover capsule** — 结构化交接胶囊在任意预算下保留「下一步行动」与硬约束，跨会话不失忆。
- **Trust boundary** — 双流审计（`journal.jsonl` + `events.log`）、跨进程仓库写锁、channel routing 冷却，以及拒绝虚报成功的 push guard。
- **Zero dependencies** — Python 3.10+，零第三方依赖，MIT。

<p>
  <a href="https://github.com/l2757429060-hub/shift-handover/actions/workflows/ci.yml"><img src="https://github.com/l2757429060-hub/shift-handover/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://pypi.org/project/shift-handover/"><img src="https://img.shields.io/pypi/v/shift-handover?style=flat-square&color=0EA5E9" alt="PyPI version" /></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="MIT" />
</p>

```bash
pip install shift-handover
handover init
```

---

### 03 · [doubao-wechat-bridge](https://github.com/l2757429060-hub/doubao-wechat-bridge)

**把豆包 CLI 接进微信。** 一条可日常使用的双向通道，让 Agent 在聊天窗口里继续工作。

- **Bidirectional** — 微信文字与图片双向收发，消息落盘、结果推回。
- **Session routing** — 列出、切换、续接豆包任意会话；会话失效自动退回默认会话，消息不丢。
- **Lightweight triage** — 短问走轻量模型快速回复，重任务再启动完整 Agent。

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="MIT" />
  <img src="https://img.shields.io/badge/Unofficial%20Integration-64748B?style=flat-square" alt="Unofficial integration" />
</p>

---

## 04 / 工程信条 · PRINCIPLES

> **Reliable beats impressive.** 先让系统在失败和交接中站得住，再谈能力边界。

- **Auditable by default** — 关键动作留下双流记录；没有证据的成功，不算成功。
- **State survives boundaries** — 上下文会压缩、进程会重启；任务、租约与交接必须落盘。
- **Evidence over narrative** — 量化研究先过数据门禁、成本约束与样本外检验；不承诺收益，只交付可复验的证据。
- **Small, composable cores** — 少依赖、清晰接口、可回滚，让下一班接手的人无需猜测。

---

## 05 / 工具箱 · TOOLBOX

| Layer | Stack |
| :--- | :--- |
| **Languages** | Python · Kotlin |
| **Agent & Automation** | SQLite · Linux · Git · GitHub Actions · PyPI · CLI · local LLM tooling |
| **Quant Research** | pandas · factor & time-series research · event-driven backtests · out-of-sample evaluation |
| **Mobile** | Kotlin · Jetpack Compose · Room |

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI" />
</p>

---

## 06 / 联系 · CONTACT

如果你也在做 **agent infrastructure**、**quantitative research tooling** 或 **developer automation**，欢迎交流。

- Email — [l2757429060@gmail.com](mailto:l2757429060@gmail.com)
- GitHub — [@l2757429060-hub](https://github.com/l2757429060-hub)

<p align="center">
  <sub>Built with restraint. Documented for the next shift.</sub>
</p>