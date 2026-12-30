---
title: OpenDesign Router
parent: Works with TrustGraph
nav_order: 1
---

# OpenDesign Router

[OpenDesign Router](https://go.open-design.ai/?utm_source=affiliate&utm_medium=creator&utm_campaign=affiliate_evergreen&utm_content=aff_085&ref=392391c580c14b2f903def38499c04ed) (built by the [OpenDesign](https://github.com/nexu-io/open-design) open-source team) provides an OpenAI-compatible unified API gateway (`https://amr-link.open-design.ai/v1`) giving TrustGraph deployments access to 100+ text, reasoning, coding, and multimodal models through a single API key.

## Why use OpenDesign Router with TrustGraph

- **One key across leading model families**: Switch between DeepSeek, Claude, GPT, Gemini, GLM, and Grok in TrustGraph without managing separate vendor accounts or billing pipelines.
- **Cost-efficient high-volume extraction**: Combine flat-rate Coding Plan subscription quota for fast, low-cost extraction models (`deepseek-v4.1-flash-1214`, `claude-haiku-5.5`, `gpt-6-luna`, `glm-5.3-flash`) with pay-as-you-go API wallet credits for flagship reasoning models (`claude-sonnet-5.6`, `claude-opus-5.6`, `gemini-4-neon`).
- **Native TrustGraph 3.2+ support**: OpenDesign is built directly into the TrustGraph Configurator for both Docker Compose and Kubernetes deployments.

## Step 1: Get an OpenDesign API Key

1. Sign up on [OpenDesign Router](https://go.open-design.ai/?utm_source=affiliate&utm_medium=creator&utm_campaign=affiliate_evergreen&utm_content=aff_085&ref=392391c580c14b2f903def38499c04ed) *(TrustGraph users receive an extra Reset Card on their first payment)*.
2. Create an API key in the [OpenDesign Cloud API Keys dashboard](https://open-design.ai/cloud/api-keys).

## Step 2: Configure TrustGraph

Open the [TrustGraph Configurator](https://config-ui.demo.trustgraph.ai/), select **OpenDesign** as your LLM provider, pick a default model, and generate your deployment bundle.

### Docker Compose / Podman Compose

Set `OPENDESIGN_API_KEY` in your `.env` file or shell environment before starting TrustGraph:

```bash
export OPENDESIGN_API_KEY=your-opendesign-api-key
```

### Kubernetes

Create the credentials secret in your TrustGraph namespace:

```bash
kubectl -n <namespace> create secret \
    generic opendesign-credentials \
    --from-literal=opendesign-key=your-opendesign-api-key
```

## Available Models in the Configurator

TrustGraph ships with a curated set of OpenDesign Router models in `opendesign.jsonnet`, defaulting to `deepseek-v4.1-flash-1214` for fast, low-cost knowledge graph extraction:

| Model ID | Best For | Billing |
|---|---|---|
| `deepseek-v4.1-flash-1214` *(default)* | Fast reasoning, tool calling, high-throughput extraction | Included in Coding Plan quota |
| `claude-haiku-5.5` | High-throughput extraction, PDF/file parsing | Included in Coding Plan quota |
| `gpt-6-luna` | Structured extraction & JSON output | Included in Coding Plan quota |
| `glm-5.3-flash` | Low-cost text, image & video understanding | Included in Coding Plan quota |
| `claude-sonnet-5.6` | High-accuracy synthesis & complex graph queries | Pay-as-you-go API wallet |
| `claude-opus-5.6` | Highest-intelligence reasoning | Pay-as-you-go API wallet |
| `gemini-4-neon` | Long-context multimodal reasoning | Pay-as-you-go API wallet |
| `grok-4.7` | General reasoning & web-style queries | Pay-as-you-go API wallet |

## Resources

- [OpenDesign Router Documentation](https://router.open-design.ai/docs/)
- [OpenDesign Pricing & Models](https://open-design.ai/pricing/)
- [OpenDesign GitHub Repository](https://github.com/nexu-io/open-design)
