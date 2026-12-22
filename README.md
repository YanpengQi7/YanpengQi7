<h1 align="center">Hi, I'm Yanpeng 👋</h1>

<p align="center">
  <b>Senior SRE @ Instacart · building production AI systems — RAG pipelines, agent workflows, and AI copilots for on-call.</b><br/>
  <b>Eval-first: I measure my AI systems, then I measure the evals themselves.</b><br/>
  <sub>Based in Greater Seattle · Turning ambiguous problems into reliable, <i>verified</i> systems — and publishing what the numbers actually say.</sub>
</p>

<p align="center">
  <a href="https://yanpengqi.com"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-yanpengqi.com-0A0A0A?style=for-the-badge&logo=vercel&logoColor=white"></a>
  <a href="https://yanpengqi.com/blog"><img alt="Blog" src="https://img.shields.io/badge/Blog-Read-1F6FEB?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/yanpeng-qi"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/YanpengQi7/awesome-ai-application-engineer"><img alt="AI Engineer Roadmap" src="https://img.shields.io/badge/AI%20Engineer-Roadmap-6E56CF?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="https://yanpengqi.com/cv"><img alt="CV" src="https://img.shields.io/badge/CV-View-2EA44F?style=for-the-badge&logo=readdotcv&logoColor=white"></a>
</p>

---

### 🚀 Featured Project

#### 🛡️ [AI Reliability Copilot](https://github.com/YanpengQi7/ai-reliability-copilot) &nbsp; [![Stars](https://img.shields.io/github/stars/YanpengQi7/ai-reliability-copilot?style=flat-square&logo=github&label=stars)](https://github.com/YanpengQi7/ai-reliability-copilot/stargazers) [![Demo](https://img.shields.io/badge/Live-Demo-success?style=flat-square)](https://ai-reliability-copilot.vercel.app) [![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](https://github.com/YanpengQi7/ai-reliability-copilot/blob/main/LICENSE)

Paste an alert. A **read-only agent** gathers evidence and returns a **cited diagnosis**: severity, ranked root-cause hypotheses, mitigation with rollback, and a postmortem draft. Self-hosted deployments can read live **Prometheus** metrics and **Loki** logs; the public demo uses sample scenarios. Available as a web app, an **MCP server**, and a **CLI**.

I treat my own AI like a system under test. I loaded telemetry from **10 simulated faults** into real Prometheus and Loki servers and checked whether it ranked the true cause first:

| | True cause ranked first | Median time | Estimated cost per run |
|---|---:|---:|---:|
| Agent, before fixes | 16 / 29 runs | 9.8 s | $0.0106 |
| **Agent, after fixes** | **24 / 29 runs** | 9.7 s | $0.0082 |
| Single call with all the evidence | 24 / 30 runs | 4.0 s | $0.0023 |

The test exposed two bugs in how evidence reached the model. It also showed that **my agent loop did not beat a single call**, which was faster and cheaper. [Method, failures and limits →](https://github.com/YanpengQi7/ai-reliability-copilot/blob/main/notes/reports/live-fault-eval.md)

Earlier findings from the same project:

> 📉 **Found that prompt v1 / v2 / v3 differences were statistical noise**, not improvement — the within-cell std was larger than every between-version delta. Caught myself before shipping a "+0.16 quality win" that was sampling noise.
>
> 🔬 **Cross-checked the judge against an independent model** (DeepSeek-judges-DeepSeek vs. Claude Sonnet 4.6). The same-family judge inflates overall scores by **+0.24 / 5 (~5%)** — concentrated in the *soft* dimensions (actionability, completeness), **zero on safety** (90% exact agreement). I had *guessed* 10–20%; measuring showed I'd overestimated.

`Next.js 16` · `TypeScript` · `Vercel AI SDK` · `DeepSeek` · `Prometheus` · `Loki` · `Supabase / pgvector` · `MCP` · `Cross-model eval`

**[⭐ Star it on GitHub](https://github.com/YanpengQi7/ai-reliability-copilot)** if you work on-call or build LLM evals — it helps other engineers find it.

---

### 💥 Breaking things on purpose

#### [outage-proof](https://github.com/YanpengQi7/outage-proof) &nbsp; [![CI](https://img.shields.io/github/actions/workflow/status/YanpengQi7/outage-proof/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/YanpengQi7/outage-proof/actions) [![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](https://github.com/YanpengQi7/outage-proof/blob/main/LICENSE)

Your database restarts for three seconds. Does your app come back? This CLI starts a copy of a Node.js app, breaks each service it connects to, and shows what goes down with it. After a fix, it repeats the same outage to prove the fix works. No code changes, no config, no dependencies.

I ran it on five database-backed open-source apps. Two of them crashed and stayed down:

| Project | What I found | Status |
|---|---|---|
| **NodeBB** | A short PostgreSQL outage crashed the forum, and its supervisor no longer restarted it. | [Issue](https://github.com/NodeBB/NodeBB/issues/15277) · [![PR](https://img.shields.io/github/pulls/detail/state/NodeBB/NodeBB/15278?style=flat-square&label=PR)](https://github.com/NodeBB/NodeBB/pull/15278) |
| **Directus** | Losing Redis ended the process: the log line about the failure was itself sent to Redis. | [![Issue](https://img.shields.io/github/issues/detail/state/directus/directus/28634?style=flat-square&label=issue)](https://github.com/directus/directus/issues/28634) |

`Node.js` · `Fault injection` · `Chaos engineering` · `SRE`

---

### 🧰 More Projects

<table>
<tr>
<td width="50%" valign="top">

#### 🧠 [mcp-recall](https://github.com/YanpengQi7/mcp-recall)

Local-first **structured memory** for Claude Code over MCP — hybrid retrieval (vector KNN + BM25 fused with **Reciprocal Rank Fusion**), local embeddings, recency-decay ranking, dedup guard. No API keys; nothing leaves the machine.

`MCP` · `sqlite-vec` · `Hybrid Retrieval` · `Local Embeddings`

</td>
<td width="50%" valign="top">

#### 📚 [Awesome AI Application Engineer](https://github.com/YanpengQi7/awesome-ai-application-engineer)

A practical AI application engineering roadmap — LLM basics → Prompt, RAG, Agent, MCP, evaluation, production — with hands-on tutorials, checklists, templates, and real RAG bad cases.

`LLM` · `RAG` · `Agent` · `MCP` · `Evaluation` · `Production`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🔍 [SRE Investigator](https://github.com/YanpengQi7/sre-investigator)

MCP-agnostic SRE skill for Claude Code — discovers whatever MCP tools are exposed, classifies them by capability, queries read-only evidence, and **keeps evidence separate from inference**.

`Claude Code Skill` · `MCP` · `Prompt design`

</td>
<td width="50%" valign="top">

#### 🗺️ [ServiceAtlas](https://github.com/YanpengQi7/serviceatlas)

AI SRE knowledge compiler — turns a codebase into source-grounded runbooks, dependency / blast-radius maps, observability-gap reports, and PR reliability-impact analysis.

`Python` · `LLM` · `Reliability` · `Runbooks`

</td>
</tr>
</table>

---

### 🛠️ Tech I reach for

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Next.js-000?style=flat-square&logo=nextdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Postgres-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vercel-000?style=flat-square&logo=vercel&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/Anthropic-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vercel%20AI%20SDK-000?style=flat-square&logo=vercel&logoColor=white"/>
  <img src="https://img.shields.io/badge/MCP-6E56CF?style=flat-square"/>
  <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
</p>

---

### 📊 GitHub Stats

<p align="center">
  <img alt="GitHub metrics" src="https://raw.githubusercontent.com/YanpengQi7/YanpengQi7/main/github-metrics.svg"/>
</p>

<sub align="center">Self-hosted via <a href="https://github.com/lowlighter/metrics">lowlighter/metrics</a> — refreshed daily by GitHub Actions, served straight from this repo (no rate-limited third-party instance).</sub>

---

### ✍️ Recent Writing

- 🆕 [I thought my prompt tuning raised quality 4%. Then I added repeats — it was noise.](https://yanpengqi.com/blog/i-thought-my-prompt-tuning-raised-quality-4-percent-it-was-noise)
- 📖 [RAG quality is mostly retrieval design](https://yanpengqi.com/blog/rag-quality-is-mostly-retrieval-design)
- 📖 [Agent systems need evals before they need more tools](https://yanpengqi.com/blog/agent-systems-need-evals-before-they-need-more-tools)
- 📖 [Model routing is a product decision, not just an optimization](https://yanpengqi.com/blog/model-routing-is-a-product-decision-not-just-an-optimization)
- 📚 [All posts →](https://yanpengqi.com/blog)

---

### 🌱 Now

- Building **eval-first AI tooling** — repeatable scenarios > manual inspection, and **validating the judges themselves** (cross-model bias measurement)
- Maintaining **Awesome AI Application Engineer** — a practical roadmap for Chinese developers learning production LLM apps
- Exploring **MCP** as a substrate for SRE / on-call workflows
- Open to chat about: production LLM systems, RAG quality, agent evals, MCP, AI infra

📬 Reach me at **[yanpengqi.com](https://yanpengqi.com)** · [LinkedIn](https://www.linkedin.com/in/yanpeng-qi)

<sub><i>"AI systems should be grounded in real data, observable when the model is wrong, and evaluated with repeatable scenarios."</i></sub>
