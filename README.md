<div align="center">
  <img src="./assets/pixel-dev.svg" alt="Pixel Dev" width="520" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3400&pause=1400&color=FF5722&center=true&vCenter=true&width=780&lines=Python+Backend+%26+AI+Agent+Engineering;FastAPI+%2B+PostgreSQL+16+%2B+Redis+7+%2B+SSE;Local+7B+Agent+%2B+MCP+Server+%2B+Sandbox+Exoskeleton;Building+verifiable%2C+rollback-safe+software..." alt="Typing SVG" />
</div>

<br/>

<div align="center">
  <h3>关于我 · About Me</h3>
  <p>
    聚焦 <b>Python 后端工程（FastAPI / PostgreSQL / Redis）</b> 与 <b>AI 应用 / Agent 工程化（Function Calling / MCP / 沙箱护栏 / 自动化评测）</b>。<br/>
    信奉 <b>「确定性代码负责事实与安全，模型负责意图推演，性能结论必须有真实压测日志支撑」</b>。
  </p>
  <p>
    日常在自建 ARM64 云端工作区（<code>cyh.codes</code>）折腾容器安全隔离、双向 Git 同步与端侧 7B 助手，<br/>
    <b>工程底线：</b>拒绝万行 God Class 与黑盒胶水，写得干净、测得透彻、回滚无损。
  </p>
</div>

<br/>

## 代表工程项目 · Featured Projects

| 项目 | 定位与技术栈 | 核心工程亮点与实测数据 | 状态 |
| :--- | :--- | :--- | :---: |
| **[TaskFlow](https://github.com/Cyh-codes/taskflow)** | **敏捷任务看板后端服务**<br>`FastAPI` · `SQLAlchemy 2.0` · `PostgreSQL 16` · `Redis 7` · `SSE` · `Docker` | • **安全鉴权与防越权**：bcrypt + HS256 JWT，全接口 `owner_id` 强绑定水平越权统一 `404`<br>• **PostgreSQL 9 万行实测优化**：联合索引 `(owner_id, status, id)` 提速 **14.61x**；游标分页对比 `OFFSET 50000` 提速 **44.10x**；`selectinload` 消除 N+1（同机房 `51 → 2` SQL 提速 **3.32x**，高延迟跨网提速 **10.75x**）<br>• **高可用与可观测**：Redis Cache-Aside（**6.72x** + 宕机降级）+ **ZSet 滑动窗口限流 (`429`)** + **`Idempotency-Key` 幂等防重** + 单 Worker 异步 SSE（含 RTX 4060 真机 7B `147 chunks` 实测并发 `/health` 零阻塞）+ `X-Request-ID` 链路日志 | [![TaskFlow CI](https://github.com/Cyh-codes/taskflow/actions/workflows/ci.yml/badge.svg)](https://github.com/Cyh-codes/taskflow/actions/workflows/ci.yml)<br>`15/15 pytest` |
| **[LocalDesk Agent](https://github.com/Cyh-codes/local_agent)** | **端侧 7B 桌面自动化 Agent**<br>`Python` · `Function Calling` · `MCP 2024-11-05` · `Pydantic v2` · `Streamlit` | • **零重型框架三层解耦**：`agent.py` / `model_client.py` / `environment.py`，支持原生 Function Calling（兼容 Ollama `content` JSON 回退）、退避重试与流式 `tool_calls` 重组<br>• **纵深安全与可逆事务**：路径穿越/敏感资产物理沙箱 + `ActionLoopGuard` + `VerificationGate` 事实门禁防谎报 + 2PC 预检/`batch_id` 原子回滚 + 跨盘符 `shutil.move`<br>• **MCP 协议与真机实测**：内置标准 **MCP stdio Server (`mcp_server.py`)** + Head-Tail 6000 字符截断 + Token/TTFT `.traj.json` 埋点；RTX 4060 `qwen2.5-coder:7b` 独立基准 **`5/5 PASS`**，8192 ctx A/B 均耗时较基线提速 **14.7%** | [![LocalDesk CI](https://github.com/Cyh-codes/local_agent/actions/workflows/ci.yml/badge.svg)](https://github.com/Cyh-codes/local_agent/actions/workflows/ci.yml)<br>`19/19 pytest` |

<br/>

<div align="center">
  <a href="https://cyh-codes.github.io/Cyh-codes/">
    <img src="./assets/play-game-btn.svg" alt="Play Slay the Bug" width="420" />
  </a>
</div>

<br/>

<div align="center">
  <img src="./assets/pixel-campfire.svg" alt="Pixel Campfire" width="480" />
</div>

<div align="center">
  <h3>技术栈 · Tech Stack</h3>
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,fastapi,postgres,redis,docker,linux,git,github,java,c,mysql,vim&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py,fastapi,postgres,redis,docker,linux,git,github,java,c,mysql,vim&theme=light" />
      <img src="https://skillicons.dev/icons?i=py,fastapi,postgres,redis,docker,linux,git,github,java,c,mysql,vim&theme=light" alt="Tech Stack" />
    </picture>
  </p>
</div>

<br/>

<div align="center">
  <img src="./assets/pixel-chase.svg" alt="Pixel Bug Chase" width="500" />
</div>

<div align="center">
  <h3>持续提交记录 · Contribution Activity</h3>
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Cyh-codes&theme=dark&hide_border=true&ring=FF5722&fire=FFB86C&currStreakLabel=FFB86C" />
      <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=Cyh-codes&bg_color=fffde7&title_color=333333&text_color=555555&icon_color=ffb86c&border_color=ffe0b2&fire=ffa000&ring=ffb300" />
      <img src="https://streak-stats.demolab.com/?user=Cyh-codes&bg_color=fffde7&title_color=333333&text_color=555555&icon_color=ffb86c&border_color=ffe0b2&fire=ffa000&ring=ffb300" alt="GitHub Streak" />
    </picture>
  </p>
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cyh-codes/Cyh-codes/output/pacman-contribution-graph-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Cyh-codes/Cyh-codes/output/pacman-contribution-graph.svg" />
      <img src="https://raw.githubusercontent.com/Cyh-codes/Cyh-codes/output/pacman-contribution-graph.svg" alt="Pac-Man Contribution Graph" />
    </picture>
  </p>
</div>

<br/>

<div align="center">
  <img src="./assets/pixel-sleep.svg" alt="Sleeping Pixel Cat" width="340" />
</div>
