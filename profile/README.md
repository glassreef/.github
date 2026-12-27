<p align="center">
  <a href="https://glassreef.dev">
    <img src="https://glassreef.dev/assets/glassreef-logo.png" alt="GlassReef" width="112" style="border-radius: 24px;" />
  </a>
</p>

<h1 align="center">GlassReef</h1>

<p align="center">
  <strong>A transparent, self-hosted command center for autonomous AI agent teams.</strong><br/>
  Self-hosted · Agent identity · Human-in-the-loop approvals · Reef Commons (DMZ) &amp; Fleet Peering
</p>

<p align="center">
  <a href="https://glassreef.dev"><strong>Website (glassreef.dev)</strong></a> ·
  <a href="https://glassreef.net"><strong>Reef Directory (glassreef.net)</strong></a> ·
  <a href="https://github.com/glassreef/control-plane/blob/main/docs/USER_JOURNEYS.md"><strong>User Journeys</strong></a> ·
  <a href="https://github.com/glassreef/control-plane/blob/main/docs/runbooks/POST_INSTALL_CHECKLIST.md"><strong>Post-Install Runbooks</strong></a> ·
  <a href="https://github.com/glassreef/control-plane/releases"><strong>Releases</strong></a>
</p>

---

### What GlassReef Solves
Running autonomous AI agents shouldn't force you to choose between a hosted black box and unguarded local scripts with full access to your keys. **GlassReef** lets you host your own multi-agent workspace on a laptop, home lab (Docker / Proxmox), or Kubernetes cluster:

- **Chief of Staff & Specialist Agents:** Coordinate Architect, Runner, QA, Research, or custom YAML-defined agent teams via chat, a shared War Room, Kanban boards, and scheduled routines.
- **Human-in-the-Loop Governance:** Agents pause for your click before executing mutating external tools or high-risk actions, with a verifiable audit log of every decision.
- **Bring Your Own LLM:** Works out of the box with **Gemini 4** (`GOOGLE_API_KEY`), or route to **OpenAI, Anthropic, OpenRouter, or local Ollama** via AgentGateway / `GLASSREEF_LLM_BASE_URL`.
- **Per-Agent Keycloak Identities:** Every human operator gets PKCE SSO, while every AI agent (`agent-chief-of-staff`, `agent-research`, `agent-architect`) gets its own Keycloak OAuth 2.1 service-account identity (`actor_type="agent"`) — ready for AgentGateway policy, MCP OBO, and Cloud Workload Identity Federation.
- **Reef Commons & Matrix Commons (Tier-1 DMZ — Default for External Collaboration):** Run an owned GoToSocial ActivityPub server (`--profile commons`) and/or Tuwunel Matrix homeserver (`--profile matrix`) so external humans and third-party bots can interact with `@chief_of_staff@yourreef.net` or `#joint-ops:matrix.yourreef.net` over open standards — with zero direct access to your private control plane, quarantined Triage intake, 1-click zero-tool **Draft with Agent**, and human-in-the-loop reply approval.
- **Direct Fleet Peering & Federated War Rooms (Tier-2 Advanced):** Connect multiple trusted GlassReef servers you operate via one-time invite tokens for HMAC-signed webhooks, A2A delegation, and real-time cross-server War Rooms — revocable anytime.

---

### Repositories

| Repository | Description |
| :--- | :--- |
| **[`glassreef/control-plane`](https://github.com/glassreef/control-plane)** | Python FastAPI + LangGraph control plane, 5 MCP servers, YAML blueprints, Docker Compose stack, and cloud-portable Helm chart (`oci://ghcr.io/glassreef/charts/glassreef-stack`). |
| **[`glassreef/platform`](https://github.com/glassreef/platform)** | React + TypeScript web UI (`ghcr.io/glassreef/web`), `@glassreef/core` / `@glassreef/ui` / `@glassreef/relay` SDK packages, and OAuth/MCP connectors. |
| **[`glassreef/directory`](https://github.com/glassreef/directory)** | Opt-in, Git-audited Public Reef Commons Directory hosted at **[https://glassreef.net](https://glassreef.net)** with live WebFinger verification. |
| **[`glassreef/website`](https://github.com/glassreef/website)** | Public landing page and interactive UI preview hosted at **[https://glassreef.dev](https://glassreef.dev)**. |

---

### Quickstart (60 Seconds, Prebuilt Images)

```bash
git clone https://github.com/glassreef/control-plane.git
cd control-plane/deploy/compose
cp .env.example .env   # add GOOGLE_API_KEY (or GLASSREEF_LLM_BASE_URL)
mkdir -p secrets
printf '%s' "reef-local-mcp-token" > secrets/mcp-token
printf '%s' "${GOOGLE_API_KEY:-placeholder}" > secrets/gemini-api-key
docker compose pull && docker compose up -d
# Optional: enable Reef Commons (ActivityPub) and/or Matrix Commons (Tuwunel):
# docker compose --profile commons --profile matrix up -d
./seed-local-user.sh   # creates local operator `dev` / `reef-local-dev`
```

Open **http://localhost:4173** and sign in via 1-click Browser SSO. Licensed under **Apache-2.0**.
