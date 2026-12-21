---
layout: post
title:  "How to get started with local LLMs"
---

# How to get started with local LLMs

Run large language models on your own hardware using **Docker**, **Ollama**, **Otari** and **OpenCode** — no API bills, no data leaving your machine.

- 🐳 **Docker** runs everything as containers — nothing to install, nothing to break on your host.
- 🦙 **Ollama** downloads and serves open-weight models on your local hardware.
- 🌐 **Otari** sits in front of Ollama as an API gateway: an OpenAI-compatible API, API-key authentication, a web dashboard, and usage statistics. It can also front remote providers (Claude, ChatGPT, …). A feature rich gateway but here we cover only basics.
- ⌨️ **OpenCode** is an AI coding agent for your terminal — here it chats with a model running entirely on your own computer.

By the end of the guide you'll have a local LLM running — and you'll have tested three different ways of interacting with it: in the **Otari** Playground, through the OpenAI-compatible API (curl or Python), and through **OpenCode**, your terminal coding agent.

The request flow:

```mermaid
flowchart TD
    app["OpenCode /<br/>Any OpenAI client"]
    subgraph docker[Docker]
      otari["Otari AI gateway<br/>(http://localhost:8000/api/v1)"]
      ollama["Ollama on local GPU"]
    end
    external_llm@{ shape: processes, label: "Cloud LLMs<br/>(not covered in this doc)" }
    app --> otari
    otari --> ollama
    otari --> external_llm
```

Only Otari touches your host network, and only on `127.0.0.1`, local inference never leaves the Docker network.

## Why this architecture?

You can absolutely use Ollama by itself — `ollama run` in a terminal works, and Ollama even exposes an OpenAI-compatible API. This stack adds two more pieces, and each earns its place for a different reason.

**Why Docker?** It's a packaging choice, not a requirement. Everything runs as containers with named volumes, so there's nothing installed on the host to break, versions are reproducible, and cleanup is one command. It also keeps the GPU-dependent component (Ollama) isolated from the gateway.

**Why Otari, when Ollama already has an API?** Ollama alone gives you a model server — including an OpenAI-compatible API — but nothing around it:

| Need | Ollama alone | With Otari in front |
|------|--------------|---------------------|
| Authentication | None — anything that can reach port 11434 can use your GPU | API keys, revocable per client |
| Usage tracking | None | Per-key usage statistics in the web UI |
| Mixing local + cloud models | Client-specific config per model, per provider's auth and naming | One endpoint, one key; models addressed as `provider:model` |
| Swapping the backend | Every client's base URL changes | Change it once in Otari's UI, clients untouched |
| Resilience | None — a failed provider means a failed request | Fallback chains across providers |
| Spending control | None | Budgets, ceilings, guardrails (see below) |

The point of the gateway is that **clients never talk to a model server directly**. OpenCode (or your own Python code, or any OpenAI-compatible tool) is configured once with `http://localhost:8000/api/v1` and an API key. If you later add a cloud model, a second GPU box, or replace Ollama with llama.cpp/vLLM, that's an Otari configuration change — the client config doesn't change at all.

Honest caveat: if you only ever want to chat with one local model from one machine, Ollama alone is enough and Otari is optional overhead. The stack above pays off as soon as you want authenticated access, usage insight, or more than one model source.

One more thing worth highlighting: **this setup is org/team-ready.** Take two steps and the same stack becomes an enterprise-grade central gateway for all AI/LLM spend:

1. **Put an HTTPS-enabled reverse proxy in front** (Nginx, Caddy, Traefik). API keys now travel encrypted, and the gateway is reachable by your whole team — not just localhost.
2. **Add external cloud providers in Otari** — OpenAI/ChatGPT, Amazon Bedrock, Azure AI Foundry, Gemini, Mistral, 40+ others. Each provider's credentials are stored in Otari, never in your apps.

That's it. Now every AI request from every app, agent and team member flows through one gateway: local models for private/sensitive work, cloud models where you need them, all behind one endpoint with one auth pattern. Spending is centrally controlled with budgets and ceilings per org, workspace, API key or provider; access control and guardrails are enforced per workspace; and observability shows who spent what on which model. Fine-grained control over all AI/LLM-related expenses — with inference for sensitive workloads still running on hardware you own. No per-seat SaaS fees, no data leaking to third parties for the local part. The single-user setup in this guide is just the smallest instance of that pattern.

## What else Otari gives you

This guide only uses Otari as a local-model gateway, but it's a full control plane for AI traffic. Worth knowing about, even if you don't set it up today:

- **Observability** — sessions and per-request views with token counts and cost, receipts per branch, spend per end user. All of this works for local models too (with `OTARI_REQUIRE_PRICING=false`, local models are routed but show zero cost).
- **Routing policies** — one endpoint in front of many providers. Name a policy, and your app sends it as the model name; Otari decides which provider actually serves it. Strategies include **fallback chains** (try model A, move to B on failure), **split traffic** (weighted distribution across models), **spill-over at rate limits**, and **tier-down on budget** (automatically switch to a cheaper model at, say, 80% of a budget). The response headers `Otari-Model` / `Otari-Fallback` tell you what really answered.
- **Budgets & spend ceilings** — define spending limits per period (daily/weekly/monthly), optionally in tokens and requests too, then enforce them by attaching a ceiling to an organization or workspace. When a budget is exhausted, Otari blocks matching requests until the reset — so a runaway agent loop can't run up a bill. (For purely local models there's no bill, but per-key usage stats still tell you what things cost if you routed them to a cloud provider.)
- **Guardrails** — inspect or block requests and responses for content safety, PII, prompt injection, hallucination, etc. A guardrail can run in `monitor` mode (verdict returned in a header, request still served) or `block` mode (refused with 403), per workspace. You can even host your own guardrail service on an open-weight safety model so no third-party key is needed.
- **Organizations, workspaces, members, SSO** — team-scale access control; each app or environment gets its own API key and workspace.

Every one of these is a dashboard toggle or an API call — none of it needs to live in your application code. Docs: <https://docs.otari.ai/>

---

## 1. Requirements

| What | Notes |
|------|-------|
| **OS** | Linux, or Windows via WSL2. Docker Desktop on macOS cannot pass an NVIDIA GPU to containers, so this guide assumes a Linux host with an NVIDIA GPU. |
| **GPU** | An NVIDIA GPU with its driver installed. Verify with `nvidia-smi` before starting. Ollama supports other GPUs or CPU only deployment too, but the guide covers only NVIDIA. |
| **nVidia Container Toolkit** | Lets Docker containers see the GPU: [install guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). |
| **Disk / VRAM** | Model files are large — the example model `qwen4:35b-a3b` is a ~36 GB download. So sufficient disk storage and RAM is needed. This model has been tried on 8GB VRAM + 64GB RAM. Browse [ollama.com/search](https://ollama.com/search) and pick a model that fits your hardware. |

Quick self-check — all three must succeed before continuing:

```bash
nvidia-smi                  # prints your GPU
docker --version            # Docker installed
docker compose version      # Compose plugin available
```

## 2. Install Docker and OpenCode

One-liners; detailed official guides linked for each.

**Docker Engine** (includes the Compose plugin):

```bash
curl -fsSL https://get.docker.com | sudo sh
```

📖 Detailed instructions: <https://docs.docker.com/engine/install/>
(Tip: follow Docker's [Linux post-install steps](https://docs.docker.com/engine/install/linux-postinstall/) to use Docker without `sudo`.)

**OpenCode** (the AI coding agent — install now or any time later):

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

📖 Detailed instructions: <https://opencode.ai/docs/>

**NVIDIA Container Toolkit** (required for GPU access from containers):
📖 <https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html>


## 3. Start the stack

Create a blank folder and put a single file named `compose.yaml` in it (contents below), then:

```bash
cd your-folder
docker compose up -d
```

**`compose.yaml`** — this is the entire setup; save it as-is:

```yaml
services:
  # Local LLM inference server with GPU acceleration.
  ollama:
    image: ollama/ollama:latest
    restart: unless-stopped
    volumes:
      # Persist downloaded models across container recreation.
      - ollama_data:/root/.ollama
    environment:
      # Ollama tuning knobs:
      OLLAMA_FLASH_ATTENTION: "1"
      OLLAMA_KV_CACHE_TYPE: q8_0
      OLLAMA_CONTEXT_LENGTH: "262144"
      # Keep the model loaded in VRAM indefinitely.
      OLLAMA_KEEP_ALIVE: "-1"
      OLLAMA_NUM_PARALLEL: "1"
      OLLAMA_MAX_LOADED_MODELS: "1"
    deploy:
      resources:
        reservations:
          devices:
            # Expose all NVIDIA GPUs to the container for model inference.
            - driver: nvidia
              count: all
              capabilities: [gpu]

  # Otari: API gateway / proxy in front of the local (and any remote) models.
  # Web UI is exposed on http://localhost:8000 (bound to localhost only).
  otari:
    image: mzdotai/otari:latest
    restart: unless-stopped
    ports:
      # Bound to localhost so it is not exposed to the network.
      # Omit 127.0.0.1, or change it 0.0.0.0 for external exposure. 
      - 127.0.0.1:8000:8000
    volumes:
      # Persist Otari's database/config/state across container recreation.
      - otari_data:/data
    environment:
      # false -> allows routing local models that have no per-token cost.
      OTARI_REQUIRE_PRICING: "false"
      # true -> applies Otari's preset pricing to known providers
      # (e.g. Claude, ChatGPT) if you route them through Otari as well.
      OTARI_DEFAULT_PRICING: "true"

volumes:
  # Named volumes managed by Docker; survive `docker compose down`.
  ollama_data:
  otari_data:
```

On first start this pulls two images (`ollama/ollama` and `mzdotai/otari`) and boots both containers. It is multiple gigabytes in size so some waiting time is involved.

Once compose services are started:

```bash
# Verify both ollama and otari services are running
docker compose ps

# Verify that ollama container sees your GPU
docker compose exec -T ollama nvidia-smi -L 
```


## 4. Find the Otari setup link

Otari auto-generates its master key on first start and prints a one-time setup link in its logs:

```bash
# Repeat this command if output is blank as container may take some time at first startup.
docker compose logs otari
```

You will see something like:

```
Otari is running at http://localhost:8000

Open this link to choose your password and finish setup:

http://localhost:8000/setup#key=otari-mk-YHRcYlf_uHF1z0J--nwgnQvN7-cys6Evy1tK9hJEZ2k

It is shown only once and carries your master key, so treat it like one.
```

Open that link in your browser. The link carries your master key and is shown only once in logs. So **Save the master key somewhere safe**.

In the browser it starts the initial setup wizard:

1. **Create your account** — email and password. This replaces the master key for day-to-day login.
2. **Workspace name** — leave the default value and continue.
3. **Connect with Otari.ai?** — choose **"No. I'll bring my own keys."** (This is about Otari's hosted cloud service; you don't need it.)
4. **Provider addition** — choose **"I'll do this later."** We add the local Ollama provider ourselves next.

You land on the workspace home screen with a button: **"Add your first provider"**.

## 5. Add the local Ollama provider

Click **"Add your first provider"**

OR

Use the **Operator** popup menu at bottom left → **Deployment**. Then click on **Hosted providers** on the left side-menu in deployment details page that appears.

OR

Open http://localhost:8000/admin/hosted-providers (the provider list page — the per-provider page at `/admin/hosted-providers/<name>` only exists once a provider has been created)

This brings up the hosted providers page. Click on **Add provider** button to bring up an input form. Use these values to fill the form:

| Field | Value |
|-------|-------|
| Provider type | `Ollama` |
| Name | `ollama` (any string works — see note below) |
| API key | *(leave empty — Ollama needs none)* |
| Base URL | `http://ollama:11434` |
| Serve models not on its list | ✅ check this box |

Three things to get right:

- **The provider name pins a request to that provider.** If you name the provider `ollama` and pull `qwen4:35b-a3b`, you address the model as `ollama:qwen4:35b-a3b` when you need certainty it reaches that provider — see the naming note in step 7.
- **The base URL must be `http://ollama:11434`** — the Docker service name. `localhost` and `127.0.0.1` don't work from inside the Otari container.
- **"Serve models not on its list"** auto-serves every model you pull in Ollama. Uncheck it and you'll have to enable each model manually later.

Since no model is pulled yet, the provider detail screen shows **"No models offered yet"** — that's expected. On to the next step.

## 6. Pull a model

```bash
# The model used in this guide (~36 GB download)
docker compose exec ollama ollama pull qwen4:35b-a3b

# Smaller alternative — for hardware with limited VRAM and RAM
# docker compose exec ollama ollama pull qwen3.5:4b-mtp-q8_0
```

Browse [ollama.com/search](https://ollama.com/search) for more models and their sizes. Model downloads are tens of gigabytes; so the pull takes a while.

Then back in the Otari UI, open the provider details screen and click **"Refresh models"** to pull the updated list:

```
http://localhost:8000/admin/hosted-providers/ollama
```

You'll need to click **Refresh models** again each time you pull a new model into Ollama later.

## 7. Chat in the browser

Once a model is available, open the Otari [Playground](http://localhost:8000/playground) and start a chat with your local model to check that it works — no API key or subscription needed.

> In the Playground, Otari auto-detects the model's vendor and may display it under a name like `alibaba/qwen4-35b-a3b`.

**How model names resolve.** Otari accepts several name variants for the same model; with a single provider, all of these resolve identically:

| `model` value | What it is |
|---|---|
| `ollama:qwen4:35b-a3b` | Pinned to the `ollama` provider — the form this guide uses |
| `ollama:alibaba/qwen4-35b-a3b` | Pinned to `ollama`, with the model's catalog id |
| `ollama/qwen4:35b-a3b` | Pinned to `ollama`, written with a slash |
| `alibaba/qwen4-35b-a3b` | The model's catalog id (`vendor/model`) — provider not named; Otari chooses |
| `qwen4:35b-a3b` | The model as Ollama names it — provider not named; Otari chooses |

The rule of thumb: **name the provider when you need certainty that a request reaches a specific provider; omit the provider and Otari's routing and fallback logic decides which provider serves the model.** With one provider every spelling is equivalent — the distinction only starts to matter once a second provider serves the same model.

> For API calls from your own code, use the provider-pinned name (`ollama:qwen4:35b-a3b`).

## 8. Create the API KEY
Any external client, like OpenCode, or your own python code requires an API key before it can connect with Otari served models. This key has to be created using the Otari Web UI.
On the workspace home screen (http://localhost:8000), open **"API keys"** from the left side-menu, create one and **copy it immediately** — Otari shows the key only once and cannot show it again.

## 9. Test the API KEY

Any OpenAI-compatible client can talk to your model using the key generated above.

Export it:
```bash
export OPENAI_API_KEY=<your API key>
```

Also export the model name:
```bash
export OPENAI_MODEL_NAME=ollama:qwen4:35b-a3b
```

> Note: These examples use **qwen4:35b-a3b** pinned to the `ollama` provider (see the naming note in step 7). If you have chosen a different name for the provider, or a different model, adjust accordingly.

**curl:**

```bash
curl http://localhost:8000/api/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d "{\"model\":\"$OPENAI_MODEL_NAME\",\"messages\":[{\"role\":\"user\",\"content\":\"Hello!\"}]}"
```

**Python (OpenAI SDK):**

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/api/v1", 
    api_key=os.environ["OPENAI_API_KEY"]
)
resp = client.chat.completions.create(
    model=os.environ["OPENAI_MODEL_NAME"],
    messages=[{"role": "user", "content": "Hello!"}],
)
print(resp.choices[0].message.content)
```

## 10. Use OpenCode as your coding agent

OpenCode is a terminal AI coding agent that speaks any OpenAI-compatible API — so it can use your local model through Otari. Point it at Otari's API endpoint and everything stays authenticated and metered in one place.

Add a **global** config so OpenCode is connected to your local model from any directory, with no per-project setup. Create the file `~/.config/opencode/opencode.json`:

```jsonc
// ~/.config/opencode/opencode.json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-models-discovery@2.6.0"],
  "providers": {
    "otari-local": {
      "name": "Otari-local",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://localhost:8000/api/v1",
        "apiKey": "<your Otari API key>",
        "modelsDiscovery": {
          "enabled": true,
          "endpoint": "/api/v1/models",
          "smartModelName": true,
          "modelInfoFormat": "otari"
        }
      }
    }
  }
}
```

### Verify the models are visible:
```bash
opencode models
```
It should return the list of models that are available to opencode. Your local model must also be there with prefix `otari-local/`. If it is missing, something must be off that needs troubleshooting.

### Start OpenCode interactive TUI from any folder:
```bash
cd any/folder
opencode
```
Inside the TUI, switch models with `/models` — it lists every discovered model (e.g. `otari-local/alibaba/qwen4-35b-a3b`).

### Non-interactive one-off opencode run:
```bash
cd your/project
opencode run "Explain this repository"
```

> Pick the model with `/models` in the interactive TUI, or use `opencode run --model provider/model` for a one-off run (`--model` is a flag of `run`, not of the interactive `opencode` command). Note the model ID spelling can differ between providers — Otari reports `alibaba/qwen4-35b-a3b` while a plain Ollama-compatible endpoint reports `qwen4:35b-a3b`. Always confirm with `opencode models`.


That's it — an AI coding agent running entirely on your own hardware, from any directory. 🎉

## Stop, restart, cleanup the LLM

```bash
# stop; models & data survive in named volumes
docker compose down          

# restart containers in place
docker compose restart          

# stop and WIPE everything that was persisted in docker volumes (models, API keys, stats etc)
docker compose down --volumes   
```

Model files and Otari's data live in named Docker volumes that survive `docker compose down` — the next `docker compose up -d` resumes where you left off. `down --volumes` is a full reset: after it you redo the setup wizard and pull your models again.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Ollama container fails to start, or `nvidia-smi` inside it shows nothing | The NVIDIA driver or Container Toolkit is missing on the host. Run `nvidia-smi` on the host and install the [Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) if needed. |
| Port 8000 already in use | Change the host-side port in `compose.yaml` (e.g. `127.0.0.1:8080:8000`) and use the new port in all URLs. |
| "Model unavailable" / 404 from the API | The model name must be one Otari recognizes — e.g. `ollama:qwen4:35b-a3b`. After pulling new models, click **Refresh models** in Otari. |
| Lost the master key / setup link | The link is only printed on first start. To reset: `docker compose down --volumes` and start over (this wipes everything). |
| Something looks wrong | Check the logs: `docker compose logs -f ollama` or `docker compose logs -f otari`. |
| Model pull is slow | Model files are tens of GB; the first download takes a while. |

## Security notes

- Otari's port is bound to `127.0.0.1` — not reachable from other machines. Keep it that way.
- **Do not expose this stack to the network without HTTPS** — API keys travel in plain text over HTTP. To expose it publicly, put a TLS-terminating reverse proxy (e.g. Nginx or Caddy) in front.
- Store your Otari API keys in a password manager; delete unused keys in the Otari UI.

## Production checklist

Taking this from "works on my machine" to "serves a team"? Work through this list:

- [ ] **TLS in front.** Put Caddy or Nginx with HTTPS on the gateway; never expose plain HTTP to a network. Update all client base URLs to `https://`.
- [ ] **Bind Otari to the proxy only.** Once a reverse proxy exists, Otari no longer needs a public port at all — keep it on an internal Docker network or `127.0.0.1`.
- [ ] **One API key per app/environment**, named meaningfully (`opencode-prod`, `ci-bot`, `alice-laptop`). Keys are revocable per client, so leaks stay contained. Delete unused keys.
- [ ] **Set budgets and spend ceilings** before connecting cloud providers — per workspace, per key, per provider. An exhausted budget blocks requests instead of producing a surprise invoice.
- [ ] **Persist and back up volumes.** `ollama_data` and `otari_data` hold your models and Otari's whole state (keys, budgets, routing). Back up the Docker volumes, or at least record which models you pulled so recovery is quick.
- [ ] **Use PostgreSQL for Otari's data.** Out of the box Otari stores everything in a SQLite file on the volume — fine for one user, but not for concurrent team traffic. Point `database_url` at a production-grade PostgreSQL (`OTARI_DATABASE_URL="postgresql://otari:…@postgres:5432/otari"`, or a managed instance with `sslmode=verify-full`), and keep `auto_migrate` on so schema migrations apply at startup. Backups, replication and connection handling then come from the database you already operate.
- [ ] **Guardrails on anything user-facing.** At minimum a prompt-injection / PII guardrail in `block` mode on public workspaces; `monitor` mode first if you're calibrating.
- [ ] **Automate updates.** Pin image versions in `compose.yaml` rather than tracking `:latest`, and update deliberately (`docker compose pull && docker compose up -d`).
- [ ] **Health monitoring.** Otari has health checks and an update-check; point your existing uptime monitoring at the gateway and watch `docker compose ps`.
- [ ] **Review usage regularly.** Sessions/Requests views show who is spending what — spot the runaway agent loop or the forgotten project before finance does.
- [ ] **Disaster recovery drill.** Once, deliberately: `docker compose down --volumes`, redo setup, re-pull models. Knowing the recovery path beats discovering it during an incident.

## Learn more

- **Otari docs:** <https://docs.otari.ai/> — usage statistics, routing, multi-provider setups.
- **Otari self-hosting:** <https://docs.otari.ai/self-hosting/self-hosted-quickstart> — deployment, configuration, SSO, health checks.
- **OpenCode docs:** <https://opencode.ai/docs/> — providers, agents, MCP servers, plugins.
- **Ollama docs:** <https://docs.ollama.com/> — model management, API, GPU tuning.
- **Docker docs:** <https://docs.docker.com/> — Engine, Compose, networking.
- **Browse models:** <https://ollama.com/search>