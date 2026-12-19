<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/desk-still.svg">
  <img align="right" width="32%" src="./assets/desk.svg" alt="Kian at his laptop with a cup of coffee and a sleeping orange cat">
</picture>

# Hi, I’m Kian

I build AI agents and model gateways in Java.

When I connected [AgentForge](https://github.com/kianWei721/agentforge) to WeCom, I had a question.

**A customer asks for a human three times. How many tickets should we open?**

I keep [one open ticket per conversation](https://github.com/kianWei721/agentforge/blob/master/docs/V0.14-wecom-handoff.md#2-关键取舍) and count each request. A support agent only has to claim the ticket once.

<table>
  <thead>
    <tr>
      <th align="left" width="235">🧰 Projects</th>
      <th align="left" width="650">📖 Engineering notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/kianWei721/agentforge">AgentForge</a></strong><br>Agent runtime</td>
      <td><a href="https://github.com/kianWei721/agentforge/blob/master/docs/V0.13-agent-through-gateway.md#6-测试与验证">Two calls, one request</a><br>When a mock gateway reported an unknown outcome, the runtime blocked the retry.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kianWei721/model-gateway">Model Gateway</a></strong><br>LLM routing</td>
      <td><a href="https://github.com/kianWei721/model-gateway#关键取舍">Could a retry cost double?</a><br>A timeout can still incur a charge. I log the estimate and check the invoice later.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kianWei721/engrag-studio">EngRAG Studio</a></strong><br>RAG evaluation</td>
      <td><a href="https://github.com/kianWei721/engrag-studio/blob/main/tasks/phase-01.md#b05-c-观测完成语义待修订">Right source, wrong answer</a><br>In one of 20 test cases, the model read “384 dimensions” and answered “512.”</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kianWei721/Vultimera">Vultimera</a></strong><br>AI image workflows</td>
      <td><a href="https://github.com/kianWei721/Vultimera/blob/a8936e1640c911632c9db19e5de538c70d451f34/tests/credits/run.ts#L253-L288">What if a user submits twice?</a><br>Concurrent requests with the same idempotency key create one task and reserve credits only once.</td>
    </tr>
  </tbody>
</table>

<p align="center">
  <picture>
    <source media="(max-width: 900px)" srcset="./assets/tech-stack-mobile.svg">
    <img src="./assets/tech-stack.svg" width="100%" alt="My tech stack includes Java, Spring, Python, TypeScript, Vue, MySQL, Redis, Elasticsearch, React and Docker.">
  </picture>
</p>

🎬 I’m also building [AI Drama Studio](https://github.com/kianWei721/ai-drama-studio). I use still frames to test the pacing of a scene before choosing which shots to render.

**Reverse Engineering & Security Research**

- Android application reverse engineering and runtime analysis
- Godot engine internals and client-side architecture
- Network protocol analysis and client-server synchronization
- Application security and business logic assessment
- Python automation and multi-instance task management

<details>
<summary>🧪 What if you deny a tool request?</summary>

I built a [small offline demo](https://github.com/kianWei721/agent-harness-study#quick-start-run-the-offline-demo) to show how the agent gets the reason for the denial and can choose its next step. You can run it without a model or API key.

</details>

[Repositories](https://github.com/kianWei721?tab=repositories) · [Bug notes](https://github.com/kianWei721/oss-contribution-lab) · [3dtiles PR](https://github.com/fanvanzh/3dtiles/pull/418)

