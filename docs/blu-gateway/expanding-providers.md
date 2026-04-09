# Expanding AI Providers

How to configure, switch, and combine AI providers on your Android Moltbot gateway.

---

## How Providers Work

Moltbot uses **auth profiles** to store API credentials and **model configuration** to route requests. The two are independent:

- **Auth profiles** — stored in `~/.clawdbot/agents/main/agent/auth-profiles.json`
- **Model config** — set in `~/.clawdbot/clawdbot.json` under `agents.defaults.model` and `models`

You can have multiple providers configured simultaneously and switch between them.

---

## Provider Setup Patterns

### OpenRouter (recommended for Android gateways)

OpenRouter proxies 200+ models from multiple providers through a single API key. Ideal for a personal gateway because you only need one key and can switch models without reconfiguring.

**Setup via onboard:**
```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot onboard --auth-choice openrouter-api-key
# Paste your API key when prompted
```

**Manual setup:**
```bash
moltbot config set auth.profiles.openrouter:manual.provider openrouter
moltbot config set auth.profiles.openrouter:manual.mode token
```

Then edit `~/.clawdbot/agents/main/agent/auth-profiles.json`:
```json
{
  "version": 1,
  "profiles": {
    "openrouter:manual": {
      "type": "token",
      "provider": "openrouter",
      "token": "sk-or-v1-YOUR_KEY_HERE"
    }
  }
}
```

**Switching models (OpenRouter):**
```bash
moltbot config set agents.defaults.model.primary "anthropic/claude-opus-4-5"
# or
moltbot config set agents.defaults.model.primary "openai/gpt-4o"
# or
moltbot config set agents.defaults.model.primary "google/gemini-2.5-pro"
# or
moltbot config set agents.defaults.model.primary "openrouter/auto"
```

OpenRouter model IDs use the format `provider/model-name`. Browse available models at [openrouter.ai/models](https://openrouter.ai/models).

**Get an API key:** [openrouter.ai/keys](https://openrouter.ai/keys)

---

### Anthropic (Direct)

Direct API access to Claude models. Lower latency than OpenRouter but only Claude models.

**Setup:**
```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot models auth setup-token --provider anthropic
# Paste your Anthropic API key when prompted
```

**Or manually** in `auth-profiles.json`:
```json
{
  "version": 1,
  "profiles": {
    "anthropic:manual": {
      "type": "token",
      "provider": "anthropic",
      "token": "sk-ant-YOUR_KEY_HERE"
    }
  }
}
```

**Model selection:**
```bash
moltbot config set agents.defaults.model.primary "anthropic/claude-opus-4-5"
# or
moltbot config set agents.defaults.model.primary "anthropic/claude-sonnet-4-5"
```

**Get an API key:** [console.anthropic.com](https://console.anthropic.com)

---

### OpenAI

Direct access to GPT models.

**Setup:**
```bash
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot models auth setup-token --provider openai
```

**Or manually:**
```json
{
  "openai:manual": {
    "type": "token",
    "provider": "openai",
    "token": "sk-YOUR_KEY_HERE"
  }
}
```

**Model selection:**
```bash
moltbot config set agents.defaults.model.primary "openai/gpt-4o"
# or
moltbot config set agents.defaults.model.primary "openai/o3"
```

**Get an API key:** [platform.openai.com/api-keys](https://platform.openai.com/api-keys)

---

### Google (Gemini)

```json
{
  "google:manual": {
    "type": "token",
    "provider": "google",
    "token": "YOUR_GEMINI_API_KEY"
  }
}
```

```bash
moltbot config set agents.defaults.model.primary "google/gemini-2.5-pro"
```

**Get an API key:** [aistudio.google.com/apikey](https://aistudio.google.com/apikey)

---

### Local Models (LM Studio, Ollama, vLLM)

Run models on your own hardware and point Moltbot at the local API endpoint.

**Important:** Local models on the Android gateway phone itself are NOT recommended. The phone's 4GB RAM can barely run the gateway. Run local models on a separate machine (GPU server, Mac Studio) and point the Android gateway at it over the network.

**LM Studio example** (running on a separate Mac/PC):

```json5
{
  models: {
    mode: "merge",
    providers: {
      lmstudio: {
        baseUrl: "http://LM_STUDIO_IP:1234/v1",
        apiKey: "lmstudio",
        api: "openai-responses",
        models: [
          {
            id: "minimax-m2.1-gs32",
            name: "MiniMax M2.1",
            reasoning: false,
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 196608,
            maxTokens: 8192
          }
        ]
      }
    }
  },
  agents: {
    defaults: {
      model: { primary: "lmstudio/minimax-m2.1-gs32" }
    }
  }
}
```

**Ollama example** (running on a separate machine):

```json5
{
  models: {
    mode: "merge",
    providers: {
      ollama: {
        baseUrl: "http://OLLAMA_IP:11434/v1",
        apiKey: "ollama",
        api: "openai-chat",
        models: [
          {
            id: "llama3.3:70b",
            name: "Llama 3.3 70B",
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 131072,
            maxTokens: 4096
          }
        ]
      }
    }
  }
}
```

See [Local Models](../gateway/local-models.md) for full documentation on local model setup.

---

## Multi-Provider Configuration

You can configure multiple providers and switch between them, or set up fallback chains.

### Multiple auth profiles

```json
{
  "version": 1,
  "profiles": {
    "openrouter:manual": {
      "type": "token",
      "provider": "openrouter",
      "token": "sk-or-v1-..."
    },
    "anthropic:manual": {
      "type": "token",
      "provider": "anthropic",
      "token": "sk-ant-..."
    },
    "openai:manual": {
      "type": "token",
      "provider": "openai",
      "token": "sk-..."
    }
  }
}
```

### Model aliases

Give models short names for easy switching:

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-opus-4-5" },
      models: {
        "anthropic/claude-opus-4-5": { alias: "Opus" },
        "anthropic/claude-sonnet-4-5": { alias: "Sonnet" },
        "openai/gpt-4o": { alias: "GPT4" },
        "openrouter/auto": { alias: "Auto" }
      }
    }
  }
}
```

### Hybrid: hosted primary + local fallback

```json5
{
  models: {
    mode: "merge",
    providers: {
      lmstudio: {
        baseUrl: "http://192.168.1.100:1234/v1",
        apiKey: "lmstudio",
        api: "openai-responses",
        models: [{ id: "local-model", name: "Local Fallback", /* ... */ }]
      }
    }
  },
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-5",
        fallback: "lmstudio/local-model"
      }
    }
  }
}
```

---

## Switching the Active Model

To change which model the gateway uses without restarting:

```bash
# Via config (requires restart)
proot --link2symlink -b $PREFIX/tmp:/tmp moltbot config set agents.defaults.model.primary "MODEL_ID"
kill $(cat ~/moltbot-gateway.pid)
# Watchdog restarts it
```

---

## Cost Considerations for Android Gateways

Since an Android gateway is typically a personal device (not a team server), cost is relevant:

| Provider | Cost Model | Best For |
|----------|-----------|----------|
| OpenRouter | Pay-per-token, many models | Flexibility, cost optimization |
| Anthropic | Pay-per-token, Claude only | Best Claude experience |
| OpenAI | Pay-per-token, GPT only | GPT preference |
| Google | Free tier available | Budget-conscious |
| Local (LM Studio/Ollama) | Free (hardware cost) | Privacy, no API costs |

**Tip:** OpenRouter's `openrouter/auto` model automatically selects a cost-effective model based on the query complexity. Good for a personal gateway where you want reasonable quality without optimizing every query.

### Controlling max output tokens (credit budgeting)

OpenRouter pre-authorizes the full `max_tokens` amount from your credits before generating a response. If a model advertises 32000 max output tokens but your key only has enough credits for 15000, you'll get a `402` error even for short prompts.

**Fix:** Set `maxTokens` on each model to a lower value (4096 is plenty for chat):

```bash
# Quick fix via a Node.js one-liner on the gateway phone:
node -e '
  const fs = require("fs");
  const p = require("path").join(process.env.HOME, ".clawdbot/clawdbot.json");
  const c = JSON.parse(fs.readFileSync(p, "utf8"));
  for (const [k, v] of Object.entries(c.agents.defaults.models || {})) {
    v.maxTokens = 4096;
  }
  fs.writeFileSync(p, JSON.stringify(c, null, 2));
  console.log("done");
'
# Then restart the gateway (kill it; watchdog restarts)
pkill -f "moltbot gateway"
```

Or set it per-model in `clawdbot.json`:

```json5
{
  agents: {
    defaults: {
      models: {
        "openrouter/google/gemini-2.5-flash": {
          alias: "Gemini Flash",
          maxTokens: 4096  // limits output to 4096 tokens per response
        }
      }
    }
  }
}
```

**Raising the limit later:** When you add more credits to your OpenRouter account, increase `maxTokens` to allow longer responses:

```bash
# Raise to 8192 (good balance of length vs cost):
node -e '
  const fs = require("fs");
  const p = require("path").join(process.env.HOME, ".clawdbot/clawdbot.json");
  const c = JSON.parse(fs.readFileSync(p, "utf8"));
  for (const [k, v] of Object.entries(c.agents.defaults.models || {})) {
    v.maxTokens = 8192;
  }
  fs.writeFileSync(p, JSON.stringify(c, null, 2));
  console.log("done");
'
pkill -f "moltbot gateway"

# Or raise for a single model only:
# Edit clawdbot.json and change maxTokens for that model entry
```

Common `maxTokens` values:
| Value | Use Case |
|-------|----------|
| 2048 | Minimal budget, short replies only |
| 4096 | Good default for chat, covers most responses |
| 8192 | Moltbot's built-in default, allows longer responses |
| 16384 | Long-form content (summaries, code generation) |
| 32000+ | Full model capability (requires sufficient credits) |

---

## Verifying Provider Configuration

After changing providers, verify the gateway picked up the change:

```bash
# Check the gateway log for the model line
tail -20 ~/moltbot-gateway.log | grep "agent model"
# Expected: [gateway] agent model: anthropic/claude-opus-4-5
```

Send a test message through any connected channel and check if you get a response.

---

## Troubleshooting

### "No auth profile found for provider X"
The auth profile is missing or misconfigured. Check `~/.clawdbot/agents/main/agent/auth-profiles.json`.

### "Model not found: X"
The model ID format may be wrong. Use `provider/model-name` format (e.g., `anthropic/claude-opus-4-5`, not just `claude-opus-4-5`).

### "402 This request requires more credits" or "can only afford X tokens"
OpenRouter pre-authorizes the full `max_tokens` before generating. Lower `maxTokens` on your models (see "Controlling max output tokens" above) or add credits at [openrouter.ai/settings/credits](https://openrouter.ai/settings/credits).

### "401 Unauthorized" or "403 Forbidden"
The API key is invalid or expired. Regenerate it from the provider's console.

### Slow responses
- Check your internet connection on the phone
- Try a different/faster model
- If using local models, ensure the model server is running and reachable from the phone's network

### "429 Too Many Requests"
You've hit the provider's rate limit. Options:
- Wait and retry (gateway handles this automatically for transient rate limits)
- Upgrade your API plan
- Switch to a different provider or model
