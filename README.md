# Yanpeng Qi

Senior SRE @ Instacart, Greater Seattle.

I break LLM servers and the apps around them on purpose, measure what users see, and send fixes upstream.

[Website](https://yanpengqi.com) · [Blog](https://yanpengqi.com/blog) · [CV](https://yanpengqi.com/cv) · [LinkedIn](https://www.linkedin.com/in/yanpeng-qi)

## A stuck model server can look healthy

When a vLLM engine freezes, its API process keeps running. `/health` still returns 200 and the queue looks empty. On Kubernetes with two replicas, the stuck one stayed in the Service and nearly half of all requests failed until the test ended.

A probe that the engine itself must answer (`/health_generate`) took the pod out of the Service in 7 seconds with fast settings, and in 64 seconds with slow ones.

[Data, alert rules and design](https://github.com/YanpengQi7/inference-outage-lab/blob/main/slo/DESIGN.md) · tested in a lab on small models, not in production

## Projects

**[inference-outage-lab](https://github.com/YanpengQi7/inference-outage-lab)**: what users see when one of two vLLM replicas is killed or frozen under load. A frozen replica is worse than a dead one: the gateway kept sending it about half of the requests. Its `fault.py` runs the same test against [your own gateway](https://github.com/YanpengQi7/inference-outage-lab#test-your-own-gateway).

**[ai-reliability-copilot](https://github.com/YanpengQi7/ai-reliability-copilot)**: [one command](https://github.com/YanpengQi7/ai-reliability-copilot#run-vllm-check-it-now) that says whether a vLLM server is stuck, overloaded or fine, and a read-only agent that takes an alert, reads metrics and logs, and returns a diagnosis with links to its evidence. I test it on recorded failures and publish the results that go against it too: on simulated faults, my agent loop [did not beat a single model call](https://github.com/YanpengQi7/ai-reliability-copilot/blob/main/notes/reports/live-fault-eval.md).

**[outage-proof](https://github.com/YanpengQi7/outage-proof)**: a command line tool that starts a copy of a Node.js app, breaks each service it connects to, and shows what else goes down. After a fix, it repeats the same outage. I also measured [what six Node.js database clients do when their server hangs](https://github.com/YanpengQi7/outage-proof/blob/main/node-client-timeouts/README.md).

**[bowout](https://github.com/YanpengQi7/bowout)**: an npm package that shuts down a Node.js service step by step, on time, and says which step got stuck. Tested against real Postgres and Redis while they are frozen. [Demo](https://yanpengqi7.github.io/bowout/).

**[flake8-tmo](https://github.com/YanpengQi7/flake8-tmo)**: finds Python database, Redis and network clients that were created without a timeout and can wait forever. Try it with `uvx flake8-tmo .`. It led me to the Airflow problem below.

**[mcp-recall](https://github.com/YanpengQi7/mcp-recall)**: incident and runbook memory for Claude Code. SQLite and local embeddings, no API keys.

## Fixes and findings in other projects

| Project | What I found | Status |
| --- | --- | --- |
| NodeBB | A short PostgreSQL outage crashed the forum, and nothing restarted it | [Merged](https://github.com/NodeBB/NodeBB/pull/15278) |
| Feast | With MySQL, simultaneous requests failed, and a few returned another entity's values | [Merged](https://github.com/feast-dev/feast/pull/7545) |
| AIBrix | The health check did not notice a stuck vLLM engine | [Docs merged](https://github.com/vllm-project/aibrix/pull/3990) |
| awesome-prometheus-alerts | The vLLM alerts missed a server that answers 200 but makes no tokens | [Merged](https://github.com/samber/awesome-prometheus-alerts/pull/717) |
| RealtimeSTT | Cancelling a transcription could freeze its bundled server, including the health check | [Merged](https://github.com/KoljaB/RealtimeSTT/pull/361) |
| FastGPT | A MongoDB outage logged users out when they reloaded | [Fixed by the maintainers](https://github.com/labring/FastGPT/issues/9235) |
| LiteLLM | When one server is down, the gateway can switch off the last working one | [In review](https://github.com/BerriAI/litellm/pull/61165) |
| llm-d | The readiness probe in the docs does not notice a stuck engine | [In review](https://github.com/llm-d/llm-d/pull/3389) |
| Apache Airflow | FTP connections have no timeout, so a task can wait forever for a server that stops responding | [In review](https://github.com/apache/airflow/pull/80116) |

## Writing

- [I took the database away from five open-source apps](https://yanpengqi.com/blog/i-took-the-database-away-from-five-open-source-apps)
- [An 18-second database outage broke my AI gateway's budgets](https://yanpengqi.com/blog/an-18-second-database-outage-broke-my-ai-gateways-budgets)
- [I thought my prompt tuning raised quality 4%. It was noise.](https://yanpengqi.com/blog/i-thought-my-prompt-tuning-raised-quality-4-percent-it-was-noise)
