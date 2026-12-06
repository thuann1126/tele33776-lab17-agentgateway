# TELE33776 Lab 17 — Secure AI Gateway with agentgateway

| | |
|---|---|
| **Name** | Thuan (Ted) Nguyen |
| **Student ID** | 991506260 |
| **GitHub** | [thuann1126](https://github.com/thuann1126) |
| **OS** | Windows 11 + WSL2 (Ubuntu) — all commands run in the Ubuntu terminal |
| **RAM** | TODO: e.g. 16 GB |
| **Gateway** | agentgateway v1.7.0 (open-source standalone binary) |
| **Fast model** | `qwen3:1.7b` (1.4 GB) |
| **Smart model** | `qwen3:4b` (2.5 GB) <!-- TODO: change if you switched smart to another tag --> |

**Why these models:** Both support tool calling in Ollama, which Claude Code, Pi and the GitHub MCP server need (gemma3 does not). `qwen3:1.7b` is small enough to answer quickly on a laptop CPU, so it handles background and quick requests as `fast`. `qwen3:4b` follows instructions and calls tools more reliably, so it is `smart` and I used it for the MCP work in Part 6. Together they fit in my RAM with a 32K context window.

---

## Architecture

```
 ┌──────────────┐   virtual key     ┌──────────────────────────────┐        ┌───────────────────┐
 │ Claude Code  │ ────────────────▶ │  agentgateway :4000          │ ─────▶ │ Ollama :11434     │
 │ Pi (pi.dev)  │  /v1/messages     │  • virtual keys + budgets    │        │  fast  = qwen3:1.7b│
 │  harnesses   │  /v1/chat/...     │  • PII + secrets guardrails  │        │  smart = qwen3:4b  │
 └──────┬───────┘                   │  • access logs / analytics   │        └───────────────────┘
        │  MCP (/mcp)               │  • cost tracking             │
        └─────────────────────────▶ │  • MCP proxy + GitHub PAT    │ ─────▶ GitHub remote MCP server
                                    │  • UI localhost:4000/ui      │        (this repo only)
                                    └──────────────────────────────┘
```

Every client talks only to the gateway. Each client has its own virtual key, and the gateway stores only the key hashes. LLM requests are checked (key, allowed model, budget, guardrails), logged and priced, then forwarded to Ollama. MCP requests are authenticated with the MCP virtual key, and the gateway attaches the GitHub fine-grained token on the way out, so the harnesses never see it. More detail is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), which the harness created through MCP in Part 6.

---

## Part 1 — Install agentgateway and Ollama

I installed the agentgateway binary with the official install script and installed Ollama inside WSL2. I raised Ollama's context window to 32K tokens (`OLLAMA_CONTEXT_LENGTH=32768`), because Claude Code sends about 10K tokens per request and about 20K once the GitHub tools are loaded. With the default 4096 context, Claude Code failed with `prompt_too_long`.

![Fig 17.1 — Versions](screenshots/fig17-01-versions.png)
*Fig 17.1 — `agentgateway --version` shows 1.7.0 and `ollama list` shows both models pulled.*

---

## Part 2 — Configure the gateway

`config.yaml` maps the client-facing names `fast` and `smart` to my two Ollama tags. The `defaults:` block sets `temperature: 0.2` <!-- TODO: your value --> because coding and tool calls need stable, repeatable output. It sets `max_tokens: 2048` <!-- TODO: your value --> because qwen3 spends tokens on reasoning before it answers, and a lower limit cut replies off.

| Setting | What it does |
|---|---|
| `config.database.url` | SQLite file behind the UI Analytics, Logs and Costs pages; also stores budget usage. |
| `config.logging.format: json` | Structured JSON logs; `scripts/start-gateway.sh` also saves them to `logs/agentgateway.log`. |
| `frontendPolicies.accessLog.add` | Adds user, key name and request cost to every request log line. |
| `frontendPolicies.accessLog.database.llm` | Prompt logging: `full` stores masked prompts and completions; `metadata` stores only usage and cost. |
| `config.standardAttributes.user` | Labels each request with the virtual key's user in Analytics. |

### Prompt-logging privacy trade-off

`full` logging stores every prompt and completion. That is valuable for incident response, abuse investigation and debugging guardrails. However, it also turns the log database into a sensitive data store that can hold source code, business data and anything the PII masks miss. `metadata` keeps who, which model, how many tokens and how much it cost, with no prompt text, so a breach of the logs leaks far less. For a real company I would choose `metadata` by default, and enable `full` only for specific high-risk keys or for a limited time during an investigation, with strict access control and short retention. That follows data minimisation under privacy laws such as PIPEDA while keeping accountability.

![Fig 17.2 — Gateway running](screenshots/fig17-02-gateway-running.png)
*Fig 17.2 — The gateway starts on version 1.7.0 with no configuration errors.*

![Fig 17.3 — UI Models](screenshots/fig17-03-ui-models.png)
*Fig 17.3 — The UI LLM > Models page shows `fast` and `smart` mapped to my Ollama models.*

---

## Part 3 — Virtual keys and budgets

I created three virtual keys with `scripts/new-key.sh`: `claude-code`, `pi` and `mcp`. The raw keys are only in `.env`. `config.yaml` holds only `keyHash: sha256:...` values, each with a `metadata.name`, my student ID as `user`, and an `allowedModels` list.

Budgets: `claude-code` has USD 0.25 per 24 hours, and `pi` has 500,000 tokens per 24 hours. Both use `onBudgetExceeded: Block`.

To prove that blocking works, I temporarily set the pi budget to `amount: 100` tokens and sent several requests. The first got through and the next ones returned **HTTP 429 budget_exceeded**. Then I set the budget back. Problems I hit along the way:
- A comment glued to a YAML line (`["fast", "smart"]# ...`) made the config invalid, so the gateway kept running the old config.
- A new terminal did not have `.env` loaded, so requests were sent without a key and returned `401 no API Key found`.

The `claude-code` USD budget also ran out during Part 6, returning 429 in Claude Code, and an unlisted model name returned `403 Model is not allowed for this API key`. Both show the per-key controls working.

![Fig 17.4 — Hashed keys](screenshots/fig17-04-config-key-hashes.png)
*Fig 17.4 — The keys section of `config.yaml` contains only SHA-256 hashes, not raw keys.*

![Fig 17.5 — Test requests](screenshots/fig17-05-test-requests.png)
*Fig 17.5 — No key and wrong key return 401, valid requests to both models return 200, and the MCP key is refused on the LLM API.*

![Fig 17.6 — Budget exceeded](screenshots/fig17-06-budget-429.png)
*Fig 17.6 — With the pi budget lowered to 100 tokens, the gateway blocks requests with 429 budget_exceeded.*

---

## Part 4 — Protect personal data (PII masking)

The request guardrail uses the built-in detectors `creditCard`, `ssn`, `email` and `phoneNumber` with `action: mask`, so the prompt is masked **before** it reaches Ollama and before it is logged. A response guard masks anything sensitive the model sends back. I sent a prompt with test card `4111 1111 1111 1111`, a test SSN, an email and a phone number. In the UI Logs, the stored prompt shows `<CREDIT_CARD>`, `<SSN>`, `<EMAIL_ADDRESS>` and `<PHONE_NUMBER>` instead of the real values.

![Fig 17.7 — PII masked](screenshots/fig17-07-pii-masked.png)
*Fig 17.7 — A prompt containing PII returns a response that contains only masked placeholders.*

![Fig 17.8 — Logs masked prompt](screenshots/fig17-08-logs-masked-prompt.png)
*Fig 17.8 — The UI Logs detail shows the masked stored prompt and the `agw.ai.guardrails` mask action.*

---

## Part 5 — Coding harnesses: Claude Code and Pi

**Claude Code:** `harness/claude-code/claude-env.sh` sets `ANTHROPIC_BASE_URL=http://localhost:4000`, reads the claude-code key from `.env` into `ANTHROPIC_AUTH_TOKEN`, and enables gateway model discovery, so `/model` lists `fast` and `smart`. No Anthropic account is needed. The warning that claude.ai connectors are disabled is expected, because the auth token points Claude Code at the gateway.

**Pi:** `harness/pi/models.json` defines an `agentgateway` provider that reads `$AGW_PI_KEY` from the environment, and `/model` switches between `agentgateway/fast` and `agentgateway/smart`.

![Fig 17.9 — Claude Code models](screenshots/fig17-09-claude-code-models.png)
*Fig 17.9 — Claude Code's `/model` picker lists the gateway's fast and smart models and gets a reply.*

![Fig 17.10 — Pi models](screenshots/fig17-10-pi-models.png)
*Fig 17.10 — Pi lists both agentgateway models and gets a reply.*

![Fig 17.11 — Logs both keys](screenshots/fig17-11-logs-both-keys.png)
*Fig 17.11 — UI Logs show requests from both the claude-code and pi keys on both models (`agw.ai.original_model`).*

---

## Part 6 — Remote GitHub MCP server through the gateway

I created a fine-grained PAT named `tele33776-lab17-mcp` that expires in 30 days. It has access to **only this repository**, with Contents, Issues and Pull requests set to read and write, and Metadata read-only. It lives only in `.env` as `GITHUB_MCP_PAT`, and the gateway attaches it to upstream requests. The harnesses connect to `http://localhost:4000/mcp` with the MCP virtual key, and the gateway exposes only the `repos`, `issues` and `pull_requests` toolsets.

Changes made through MCP tool calls:
1. Issue **"Lab 17 checklist"** with Parts 1–8 as a task list. <!-- TODO: link -->
2. Branch `docs/architecture` with `docs/ARCHITECTURE.md`, plus a pull request. <!-- TODO: link -->
3. A "Security controls" table added to README on a new branch, plus a pull request. <!-- TODO: link -->

**What worked and what did not:**
- At first, the gateway logs showed only `server/discover`, `tools/list`, `resources/list` and `prompts/list`, with no `tools/call`. The model claimed the task was done without calling any tool.
- Claude Code's prompt plus the tool definitions (about 21K tokens) exceeded Ollama's default 4096 context, so I raised it to 32K.
- The `claude-code` USD budget ran out during long sessions and returned 429.
- In codemode, the small model wrote buggy scripts. It used `await searchTools(...)[0]`, which indexes the Promise before awaiting it. It invented a nested `tools.mcp__github.createIssue`, while the real names are flat, like `tools.mcp__github__create_branch`. It also put `owner/repo` in one field.
- What worked: listing the tool names first, then giving the model an exact script with `owner` and `repo` as separate fields.

![Fig 17.12 — Fine-grained PAT](screenshots/fig17-12-pat-scope.png)
*Fig 17.12 — The PAT is limited to this one repository with only the Contents, Issues and Pull requests permissions (token value not shown).*

![Fig 17.13 — MCP list](screenshots/fig17-13-mcp-list.png)
*Fig 17.13 — `claude mcp list` / `pi mcp list` show github connected through localhost:4000/mcp.*

![Fig 17.14 — Tool call](screenshots/fig17-14-tool-call.png)
*Fig 17.14 — The harness makes a GitHub MCP tool call.*

![Fig 17.15 — Result on GitHub](screenshots/fig17-15-github-result.png)
*Fig 17.15 — The resulting issue / PR on GitHub, authored by my account and created by the agent.*

![Fig 17.16 — MCP in logs](screenshots/fig17-16-mcp-logs.png)
*Fig 17.16 — Gateway log lines show `protocol: mcp`, `mcp.method.name` and `key_name: mcp-client` for user 991506260.*

---

## Part 7 — Logs, analytics and cost

### Pricing rationale

My laptop draws about 60 W while generating about 25 tokens/s. At $0.13/kWh (Ontario):
60 W ÷ 25 tok/s = 2.4 J per token → 1M tokens = 2.4 MJ = 0.667 kWh → about **$0.09 per 1M tokens** in electricity.
I tripled that to cover hardware wear and my time.

| Model | Input (USD / 1M) | Output (USD / 1M) | Why |
|---|---|---|---|
| fast (`qwen3:1.7b`) | 0.10 | 0.27 | 3× the electricity estimate |
| smart (`qwen3:4b`) | 0.20 | 0.60 | Slower and more power per token, so about double |

The prices are in `costs/local-model-costs.json` under provider `ollama`. The model keys match the Ollama tags exactly.

### Cost report

<!-- TODO: fill from the UI Analytics page -->
| Model | Requests | Input tokens | Output tokens | Made-up cost (USD) |
|---|---|---|---|---|
| fast (qwen3:1.7b) | TODO | TODO | TODO | TODO |
| smart (qwen3:4b) | TODO | TODO | TODO | TODO |
| **Total** | TODO | TODO | TODO | TODO |

### Hand check of one request

<!-- TODO: replace with numbers from your log entry -->
Request on `smart`: input = **N_in** tokens, output = **N_out** tokens.

cost = N_in × 0.20 / 1,000,000 + N_out × 0.60 / 1,000,000 = **$X**

Gateway value (`agw.ai.usage.cost.total`): **$X**. The two match.

![Fig 17.17 — Analytics](screenshots/fig17-17-analytics.png)
*Fig 17.17 — UI Analytics shows requests, tokens and cost on both models.*

![Fig 17.18 — Costs](screenshots/fig17-18-costs.png)
*Fig 17.18 — The UI Costs page shows my made-up prices for the two Ollama models.*

![Fig 17.19 — Cost check](screenshots/fig17-19-cost-check.png)
*Fig 17.19 — The gateway's cost for one request matches my hand calculation.*

---

## Part 8 — Two security features I researched

### Feature 1 — Secrets / credentials guard

**Threat:** Developers and coding agents often paste config files, `.env` contents or stack traces into prompts. That sends live passwords, API keys and private keys to the model provider and stores them in prompt logs, where anyone with log access can read them. Blocking these prompts at the gateway stops the credential from ever leaving the organisation. Source: [agentgateway regex guardrails](https://agentgateway.dev/docs/standalone/latest/documentation/llm/prompt-guards/regex/).

**Config:**
```yaml
- regex:
    action: reject
    rules:
      - pattern: "(?i)password\\s*[=:]\\s*\\S+"
      - pattern: "-----BEGIN [A-Z ]*PRIVATE KEY-----"
      - pattern: "github_pat_[A-Za-z0-9_]{20,}"
      - pattern: "ghp_[A-Za-z0-9]{36}"
      - pattern: "AKIA[0-9A-Z]{16}"
      - pattern: "sk-[A-Za-z0-9_-]{20,}"
    rejection:
      status: 403
      headers:
        content-type: application/json
      body: '{"error":{"type":"secret_detected","message":"Request blocked: prompt contains a credential or private key."}}'
```

**Test:**

| Prompt (fake secrets only) | Result |
|---|---|
| `Fix my config: db_user=admin password=Hunter2024!` | 403 secret_detected |
| `-----BEGIN RSA PRIVATE KEY----- MIIEow... explain this` | 403 secret_detected |
| `What is a strong password policy?` | 200 (not blocked) |

![Fig 17.20 — Secrets guard](screenshots/fig17-20-secrets-guard.png)
*Fig 17.20 — Prompts containing a password or private key are rejected with 403, while a normal prompt passes.*

**Limitation:** Regex only catches known formats. A secret that is split up, base64-encoded, written as `pwd: ...`, or in a custom token format gets through. Tool-call arguments are also not scanned unless `toolInput` is added to the guard's `scope`. A stronger setup would add entropy-based detection, such as gitleaks or trufflehog.

### Feature 2 — TODO: name of your second feature

<!-- TODO: fill in. If you did the prompt-injection guard, you can adapt this: -->
**Threat:** TODO (2–3 sentences in your own words, with a link to the source).

**Config:**
```yaml
# TODO: paste your snippet
```

**Test:** TODO (what you sent and what happened).

![Fig 17.21 — Feature 2](screenshots/fig17-21-feature2.png)
*Fig 17.21 — TODO: what this proves.*

**Limitation:** TODO (one way an attacker could still get around it).

---

## Secrets handling

- Raw virtual keys, the GitHub PAT and `SESSION_KEY` live **only** in `.env`, which is listed in `.gitignore` and was never committed.
- `.env.example` contains only variable names with empty values.
- `config.yaml` contains only `sha256:` key hashes and a reference to the `GITHUB_MCP_PAT` environment variable, never the value.
- `harness/claude-code/claude-env.sh` and `harness/pi/models.json` read keys from the environment (`$AGW_PI_KEY`), not from the file.
- `claude mcp add` stored the MCP key in my user config (`~/.claude.json`), not in a project `.mcp.json` in this repo.
- `data/` (the SQLite database with prompts) and `logs/` are in `.gitignore`.
- I checked `git status` and `git diff --cached` before every push, and blurred or cropped secrets out of all screenshots.
- Test data used fake secrets and published test card numbers only.
- The GitHub PAT is scoped to this single repository and expires after 30 days.

**History check:**
```
$ git log --all -p | grep -nE "github_pat_|ghp_|agw_[a-z-]+_[0-9a-f]{32}" || echo "clean"
clean
```
<!-- TODO: run it yourself right before submitting and paste the real output. Note: the regex patterns in the Part 8 snippet above are patterns, not secrets; if they match the grep, explain that here. -->

**GitHub protection:** Secret scanning: **On** · Push protection: **On** <!-- TODO: confirm in Settings → Advanced Security -->

---

## Reflection

All term, the firewall sat between users and the internet so we could see, control and log traffic. The AI gateway does the same job for AI traffic, but at the application layer, where it understands prompts, models, tokens and tool calls instead of only IPs and ports. Virtual keys with allowed models and budgets act like per-user firewall rules and quotas, and a 429 or 403 is the gateway's version of a deny rule. Guardrails go further than a packet filter, because they inspect content and can mask PII or reject secrets, much like a DLP or IPS policy. The access logs and analytics play the role of firewall logs and a SIEM feed, with the added value of cost per user. Least privilege showed up twice: each client had its own key with only the models it needed, and the GitHub token was scoped to one repo and three permissions and never left the gateway. Before using this at a company, I would add TLS and SSO-protected access to the UI, send logs to a central SIEM with retention rules, switch prompt logging to `metadata`, add an MCP tool allowlist and read-only defaults, and run new guardrails in audit mode before enforcing them.
