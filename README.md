## TuringTrust.ai

**Enterprise AI Governance Platform**

We're building the infrastructure layer that makes enterprise AI trustworthy by default.

### What We Do

TuringTrust gives data governors, CISOs, and platform teams a single platform to govern LLM usage across their organization:

- **Policy Engine** — Granular, version-controlled policies for who can use which models, with what data
- **Guardrails** — Real-time PII detection, toxicity filtering, hallucination scoring on every request
- **API Gateway** — Unified proxy for OpenAI, Anthropic, Google, Azure, and Bedrock
- **FinOps** — Token tracking, budgets, alerts, and chargeback reports by team/project
- **Compliance** — Auto-generated audit reports for SOC 2, HIPAA, and the EU AI Act

### Integration

```python
# One-line change — route through TuringTrust
from openai import OpenAI
client = OpenAI(
    api_key="sk-...",
    base_url="https://gateway.turingtrust.ai/v1",
    default_headers={"X-TT-Key": "tt_live_..."}
)
