# Hi, I'm Denis

I'm a platform engineer who builds AI agents and the infrastructure that runs them.

I care about agents you can trust: they run in locked-down sandboxes with only the access they need, show where an answer came from, and leave a trail you can check afterwards.

**What I do**
- **Platform engineering:** internal developer platforms, GitOps and AIOps on AWS and Kubernetes
- **Applied AI:** agent systems, GraphRAG and LLM observability

---

## <sub><img src="img/karto-fav.svg" width="24"></sub> Karto

[karto.im](https://karto.im)

An MCP proxy that turns results from multiple tools into a single context graph an AI agent can query.

Karto builds a graph for each session, linking records across MCP servers only when identifiers match exactly. When the agent asks *“How are these records connected?”* it gets a path through the graph. Every step cites the tool call it came from, so you can verify the answer after the chat ends.

- 💻 [Source](https://github.com/alterminder/karto) — open source, Apache 2.0
- ▶️ [Watch an incident replay](https://karto.im/scenarios)
- 🥉 3rd of 700+ projects, [Relate by Neo4j Hackathon 2026](https://neo4j.com/blog/graph-database/announcing-the-winners-of-the-relate-hackathon-2026/)

**Stack:** Python · FastMCP · Relate

---

## <sub><img src="img/korca-fav.png" width="24"></sub> Korca

A support-ticket triage agent that answers one question support teams ask dozens of times a day: *who should handle this?*

Instead of matching keywords, Korca models a team's expertise as a Neo4j knowledge graph: who's resolved this kind of ticket, who knows this client, who owns the relevant SOP. It routes on that. In production it routes correctly **more than 90% of the time**.

- 📖 [How it works](https://medium.com/neo4j/switchboards-to-subgraphs-building-a-triage-agent-on-a-neo4j-knowledge-graph-842871a288bc) — published on the Neo4j blog
- 💻 [Source](https://github.com/alterminder/korca-aura-agent) — open source, MIT
- 🥉 3rd of 40+ projects, Neo4j Aura Agent Hackathon

**Stack:** Neo4j Aura · Aura Agent · FastAPI · Celery · Gemini embeddings · React

---

## <sub><img src="img/kross-fav.svg" width="24"></sub> Kross

[kross.im](https://kross.im)

A negotiation simulator for humanitarian negotiators. Trainees practise against an AI counterpart (a checkpoint commander, a camp authority, a police chief) and get evidence-based feedback on every turn.

The model only describes; code decides. An LLM labels what the trainee said (every label must quote their words or it's dropped) and plays the counterpart, while plain rules move the hidden dials (trust, rigidity, hostility) and decide the outcome. Every change is logged with its reason, so a trainer can always see *why* the counterpart softened or walked away.

- 💻 [Source](https://github.com/alterminder/kross) — open source, Apache 2.0
- 🏁 Started at the ICRC challenge, Swiss {ai} Weeks Geneva Hackathon (Sept 2026)

**Stack:** FastAPI · PostgreSQL · React · TypeScript · any OpenAI-compatible model

---

## 🏠 Homelab

<img src="img/rck.jpg" align="right" width="320">

A highly available Kubernetes cluster at home, where I run and break things before they reach production at work.

- **Cluster:** 3 control planes and 3 workers on Proxmox, with Cilium (eBPF) and Longhorn
- **GitOps:** ArgoCD, Kargo and Argo Rollouts, with Kyverno admission policies and Infisical for secrets
- **AI coding platform:** tasks go from planning to a reviewed pull request, orchestrated by Temporal, with agents sandboxed in gVisor
- **LLM gateway:** agentgateway in front of LiteLLM, with keys managed by [my own open-source operator](https://github.com/alterminder/litellm-virtualkey-operator)
- **Observability:** Prometheus, Grafana, Loki and Tempo

<br clear="right">

---

## Tech

- **Cloud & Platform:** `AWS (ECS, Fargate, Lambda, RDS, SQS)` `Kubernetes (EKS, Helm, Karpenter)` `Terraform/OpenTofu` `Docker`
- **GitOps & CI/CD:** `ArgoCD` `Argo Workflows` `GitHub Actions` `Infisical`
- **Observability:** `Prometheus` `Grafana` `Loki` `Langfuse (LLM tracing & cost)`
- **AI / LLM Systems:** `Neo4j & knowledge graphs` `GraphRAG & hybrid retrieval` `agents (PydanticAI, LangGraph)` `LiteLLM`
- **Languages & Data:** `Python (async, FastAPI)` `TypeScript/React` `Go` `PostgreSQL` `Redis` `Cypher`

---

## 📜 Certifications

<table>
  <tr>
    <td align="center" width="220"><img src="img/amazon_web_services_logo.jpeg" width="100"><br><b>AWS Certified<br>Solutions Architect</b></td>
    <td align="center" width="220"><img src="img/hashicorp_logo.jpeg" width="100"><br><b>HashiCorp Certified:<br>Terraform Associate</b></td>
    <td align="center" width="220"><img src="img/neo4j_logo.jpeg" width="100"><br><b>Neo4j Certified<br>Professional</b></td>
  </tr>
</table>
