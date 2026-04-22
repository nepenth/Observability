As a Consulting Director, my recommendation framework for a large engineering organization with existing observability investments (Datadog, Splunk, or Dynatrace) would prioritize pragmatism, leverage of sunk costs, minimal disruption, and rapid value delivery. We start from the reality that these clients already have mature APM/infra monitoring, contracts, dashboards, alerting, and team expertise. The goal is not rip-and-replace, but to intelligently extend or layer AI-specific capabilities for LLM/agent tracing, evaluations (e.g., hallucination detection, RAG quality), cost attribution, drift detection, and org-wide governance.
Initial Assessment (Always First Step)
Before recommending specifics, we run a short discovery engagement (2–4 weeks):

Map current AI footprint (LangChain/LangGraph, LlamaIndex, custom agents, RAG pipelines, multi-provider usage like OpenAI + Anthropic + Bedrock).
Identify pain points (e.g., “can’t debug why an agent loop failed,” “token costs exploding with no attribution,” “no visibility into production agent behavior,” compliance/governance gaps).
Audit existing platform maturity (how deeply Datadog/Splunk/Dynatrace is used for traces/metrics/logs; any current LLM features enabled?).
Assess data sovereignty, scale (token volume, request rate), and multi-team needs.
Define success criteria and ROI model (e.g., faster MTTR, 20–40% cost optimization via routing/evals, reduced shadow AI spend).

This informs a tailored roadmap rather than a one-size-fits-all tool pitch.
Recommended Solution Options (Tiered by Complexity & Leverage)
Here are the practical options we typically present, ranked from lowest-friction to more transformative. All emphasize OpenTelemetry (OTel) as the standardization layer—nearly every modern AI observability tool supports OTLP export, enabling correlation between AI traces and existing infra/app data without lock-in.
Option 1: Enhance & Extend Existing Platform (Quickest Win – Recommended Starting Point for Most Clients, 4–8 Weeks to Value)

What it looks like: Activate and expand native AI/LLM monitoring features in their current tool.
Datadog LLM Observability: Adds LLM-specific spans (prompts, responses, token usage, tool calls), unified dashboards correlating AI behavior with infra metrics (e.g., “high latency in agent step caused by DB query”), alerts, and APM integration. Supports major frameworks via auto-instrumentation or callbacks. OTel-compatible.
Splunk or Dynatrace equivalents: Similar extensions for AI agent/LLM monitoring, with strong AIOps for root-cause analysis across the full stack.

Architecture: AI code (instrumented via OTel SDK or framework handlers) → existing collector/agent → Datadog/Splunk/Dynatrace backend. No new tools; same UI and workflows for ops/SRE teams.
Pros: Zero new contracts or learning curves; immediate correlation of AI issues with traditional observability; leverages existing pipelines and retention policies.
Cons/Limitations: Excellent for call-level metrics and infra correlation, but often lighter on deep multi-step agent causal chains, prompt versioning, or built-in evaluations compared to specialized tools. Can become expensive at very high AI telemetry volumes.
When to recommend: If AI usage is moderate, teams are already deep in the existing platform, or the priority is “visibility now” with minimal change. Many clients start here for quick wins (e.g., cost dashboards and basic tracing) before layering more.

Option 2: Augment with a Specialized AI Observability Layer (Best Balance for Depth + Existing Investments, 6–12 Weeks)

What it looks like: Deploy a purpose-built AI/LLM platform (self-hosted where possible for data control) alongside the existing APM. Use OTel to dual-export traces: AI-specific details to the new tool + correlated spans to Datadog/Splunk/Dynatrace.
Top recommendations:
Langfuse (open-source/MIT, self-hostable): Full end-to-end tracing, session/multi-turn support, prompt management/versioning/playground, evaluations (custom + LLM-as-judge), cost tracking, and analytics. Widely adopted by Fortune 500 orgs. Excellent for standardizing across engineering teams.
Arize Phoenix (open-source core; enterprise AX tier available): OTel-native, strong on production monitoring, drift detection, embedding visualization, clustering for issue detection, and agent workflow tracing. Great for RAG/LLM quality and scale.
LangSmith (if heavy LangChain/LangGraph usage): Deep integration for agent execution trees and evals; recent strong OTel support.

Architecture: AI apps instrumented once (SDKs or auto-instrumentation for OpenAI, Anthropic, Bedrock, etc.) → OTel collector → specialized backend (Langfuse/Phoenix) and existing APM. Optional lightweight gateway (see Option 3) in front. Centralized AI dashboards (evals, costs per team/project, hallucination trends) + correlated views in existing tool.

Pros: Purpose-built for AI nuances (evals, agent debugging, prompt governance) that pure APM extensions lack; self-hosting option for compliance/cost at scale; portable data via OTel; proven at enterprise volume.
Cons: Adds a second UI (mitigated by correlation and unified alerting); requires some instrumentation effort.
When to recommend: When clients need robust evaluations, agent observability, or cost optimization beyond basic metrics. This is our most common recommendation for large engineering orgs—it complements rather than competes with Datadog/Splunk/Dynatrace.

Option 3: Introduce an AI Gateway Layer + Observability (For Governance, Multi-Provider Control & Scale, 8–16 Weeks)

What it looks like: Deploy a proxy/gateway as the single entry point for all AI calls across the organization. This adds routing, fallbacks, caching, policy enforcement, unified billing, and built-in observability—then feeds enriched traces to existing APM + specialized tools.
Top pick: Portkey (open-sourced in March 2026 after handling 2T+ tokens/day at enterprise scale). Unified API for 250+ models, real-time metrics, usage policies, model catalog, and MCP support for agents. Self-hostable; exports observability data.
Alternative: Helicone (open-source gateway + observability platform).
Optional: Cloudflare AI Gateway (managed, if they already use Cloudflare edge).

Architecture: Apps call gateway (minimal code change via proxy/SDK) → gateway handles routing/policies/caching + captures traces/metrics → forward to Langfuse/Phoenix (for evals) and Datadog/Splunk (for correlation). Org-wide visibility into spend, compliance, and performance.
Pros: Solves real production pains (token cost overruns, provider sprawl, governance) at company scale; acts as “standard reference architecture” for engineering teams; strong ROI via optimization.
Cons: Adds a hop (low latency overhead, ~20–40ms); governance focus may be overkill if usage is simple/single-provider.
When to recommend: High multi-LLM usage, cost governance needs, agentic workflows, or desire for centralized control without full SaaS dependency.

Option 4: Hybrid/Enterprise Pipeline Approach (For Very Large or Regulated Orgs)

Combine elements: Observability pipeline tool (e.g., Cribl) for routing/normalizing high-volume AI telemetry + gateway (Portkey) + specialized layer (Langfuse/Phoenix) + existing APM. Add internal standards, playbooks, and possibly custom evals.
Ideal when telemetry volume is massive or strict data routing/compliance rules apply.

High-Level Implementation Look & Engagement Model
A typical engagement delivers:

Phased Rollout:
Pilot (4–6 weeks): Instrument 1–2 high-impact AI applications (e.g., production agent or RAG system). Deploy chosen option(s). Demonstrate value (e.g., “identified $X monthly waste via cost attribution” or “reduced agent debug time from days to hours”).
Standardization (Next 4–8 weeks): Define org-wide instrumentation guidelines, AI SLOs (latency, cost, quality thresholds), eval criteria, and alerting. Train teams (workshops + runbooks). Build shared dashboards.
Scale & Optimize (Ongoing): Org-wide rollout, integration with CI/CD/agent deployment, continuous improvement via evals, and governance (who can use which models?).

Technical Architecture (Text Description): AI workloads (various teams/frameworks) → [Optional Gateway for control] → OTel-instrumented traces/metrics (prompts, responses, tool calls, token counts, evals) → Dual export to specialized AI backend (deep insights) + existing APM (correlation with infra) → Unified views/alerts. Self-hosted components behind VPC for security.
Key Outcomes Delivered: End-to-end visibility into AI behavior and costs; proactive issue detection (drift, hallucinations); faster iteration/debugging; cost governance; compliance-ready audit trails; reduced tool sprawl via OTel.
Change Management: Focus on developer experience (light instrumentation), executive dashboards for ROI, and upskilling (our firm often provides training playbooks).

Why This Approach Works for Large Clients

Pragmatic & Low-Risk: Starts with what they already pay for and know.
Future-Proof: OTel prevents lock-in; self-hosted options (Langfuse, Phoenix, Portkey) give data control.
Scalable & Cost-Effective: Avoids exploding Datadog bills at AI telemetry volumes; specialized tools often have favorable economics for AI-specific data.
Proven at Scale: These combinations are used by Fortune 500 engineering orgs handling massive AI workloads.

Next Steps I’d Propose to the Client: A 2-week discovery workshop + scoped PoC on one application, with clear success metrics and a 90-day roadmap. This positions us as trusted advisors who optimize their stack rather than selling new tools.
This framework has consistently delivered strong client outcomes—faster time-to-value, measurable ROI, and long-term platform health. If the client shares more specifics (current stack details, primary AI use cases, or biggest pain points), I can refine this further.
