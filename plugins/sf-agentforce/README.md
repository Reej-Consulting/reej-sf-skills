# Salesforce — Agentforce & Data 360

Agentforce avancé (tests, observabilité, persona, migration Einstein Bots, canaux), Data 360 / Data Cloud, Models API. L'écriture d'Agent Script est dans sf-core.

20 skills, copie de [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) au commit `b7627a93` (2026-12-11). Ne pas éditer à la main : régénéré par `scripts/sync.py`.

Dépend de `sf-core` (socle), installé automatiquement avec ce plugin.

| Skill | Description |
|---|---|
| `afcc-setup-coordinate` | Orchestrates end-to-end headless setup of Agentforce Contact Center (AFCC) on a Salesforce org. Scans the org first, presents a delta plan for approval, then sequentially provision… |
| `agentforce-bot-upgrade` | Use this skill to upgrade Einstein Bots into Agentforce agents end-to-end in a single pass, orchestrating per-bot Agent Spec generation, agentforce-generate authoring, and post-con… |
| `agentforce-d360-analyze` | Data Cloud 360° view of a single Agentforce session. TRIGGER when user asks to trace, inspect, summarize, or describe a specific Agentforce session by session id (Agent Session UUI… |
| `agentforce-hyperclassifier-configure` | Onboard a customer org and evaluate or improve Agentforce HyperClassifier routing descriptions against labeled utterances. TRIGGER for classifier evaluation, expected-versus-actual… |
| `agentforce-observe` | Analyze production Agentforce agent behavior using the Agentforce Analytics Foundations semantic model, session traces, and manage Agent Health Monitoring (AHM) alerts. TRIGGER whe… |
| `agentforce-offline-experimentation-run` | Use this skill when users want to execute this workflow when a user wants to test how a different LLM model would handle existing Agentforce agent conversations. Trigger when users… |
| `agentforce-persona-generate` | Use to design an AI agent persona — identity, voice, tone, behavioral style, guardrails — and encode it into Agent Script (.agent files) or Agentforce Builder field values. Runs fo… |
| `agentforce-test` | Write, run, and analyze structured test suites for Agentforce agents — functional AND security. TRIGGER when: user writes or modifies test spec YAML (AiEvaluationDefinition); runs … |
| `agentforce-voice-generate` | Adapts Agentforce Agent Script for voice: migrates a chat agent, optimizes a voice agent, or drafts voice sample dialogs from requirements. Rewrites what the agent says and does an… |
| `agentforce-voice-readiness-analyze` | Audit a voice agent (Agentforce Agent Script, its Apex and Flows, permission sets, or a plain system prompt) for everything that goes wrong on a live phone call, then write a sever… |
| `data360-ace-agent-configure` | Register and manage Salesforce Data 360 ACE (Agentic Context Engine) agents end to end — create/register, list and view, edit, deregister, enable context and memory (with a readine… |
| `data360-ace-telemetry-observe` | Monitor Salesforce Data 360 ACE (Agentic Context Engine) from Data Cloud telemetry: last-24h rates for context retrieval, memory and errors versus the 7-day average, with metric de… |
| `data360-code-extension-generate` | Create, develop, test, and deploy Data 360 (Data Cloud) Code Extensions with the sf CLI data-code-extension plugin and the salesforce-data-customcode Python SDK. Use this skill whe… |
| `data360-context-pack-generate` | Author, review, and test Salesforce ACE Context Pack Markdown (.md) from a use case and dataspace schema. Use for Context Pack generation, reusable pack templates, parameter design… |
| `platform-agenticsetup-categories-get` | Get agentic setup prompt categories from a connected Salesforce org using the Connect API via sf api request rest. Use this skill to call GET /services/data/vXX.0/agenticsetup/cate… |
| `platform-models-api-configure` | Configure (or troubleshoot) an AI coding agent or CLI to route through the Salesforce Models API using a signed OrgJWT. Use this skill when pointing an agent at the Salesforce mode… |
| `platform-tracing-agentforce-configure` | Generate AgentforcePlatformTracingSettings metadata to enable or disable Agentforce agent execution trace spans flowing to Data Cloud. Use this skill for any AgentforcePlatformTrac… |
| `service-agentforce-channel-configure` | Wires an existing, active Agentforce agent to a channel by resolving a fallback queue, setting up inbound routing (either PATCH SessionHandlerId on the MessagingChannel, or an inbo… |
| `service-agentforce-contact-center-coordinate` | Coordinates end-to-end setup of an Agentforce Contact Center voice channel: gathers country and phone-number-type selections, procures a chosen number, resolves its CommunicationCh… |
| `service-agentforce-human-escalation-configure` | Use to configure and verify Agentforce agent-to-human escalation, including human handoff, a staffed fallback queue, and failure-threshold directives. Triggers: configure agent esc… |
