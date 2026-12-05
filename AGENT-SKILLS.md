# Agent skills and useful protocols

External agent-skill repositories and related tools that could improve how Muse works, including for tasks Daniel has not asked about yet. Found 2026-12-05.

Caution: outside skills are instruction files. Review before adapting; do not install blindly. Prefer MIT/Apache/GPL-licensed projects and check what commands, network access, and credentials a skill expects.

## Meta-skills: improve the skills themselves

- [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) — MIT. Trains reusable natural-language skills for frozen LLM agents through trajectory-driven edits and validation gates.
- [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) — Apache-2.0. Evaluates agent skills/plugins with quality gates, security scanning, harness compatibility, and semantic-overlap checks.
- [berabuddies/Semia](https://github.com/berabuddies/Semia) — Apache-2.0. Security audit for AI agent skills.
- [prompt-security/clawsec](https://github.com/prompt-security/clawsec) — AGPL-3.0. Security skill suite with drift detection for agent identity/instruction files.
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) — MIT. Curated collection of 1000+ agent skills.
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — large curated agent-resource list; license not asserted in search metadata.
- [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) — MIT. Hub for skills, agents, commands, hooks, plugins, and marketplace collections.

## Research, memory, and knowledge

- [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) — MIT. Literature review, research design, project memory, manuscript writing, cross-agent delegation.
- [modelscope/Awesome-Vibe-Research](https://github.com/modelscope/Awesome-Vibe-Research) — Apache-2.0. AI-assisted scientific research agents, skills, workflows, and tools.
- [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) — MIT. Self-organizing Obsidian second brain; sources are read, linked, and filed into a knowledge graph.
- [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) — Apache-2.0. Persistent agent memory with REST API, knowledge graph, and autonomous consolidation.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — MIT. Large collection of MCP servers for connecting agents to tools and data.

## Design, media, and making things

- [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) — MIT. DESIGN.md and SKILL.md design-skill files for agentic tools.
- [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) — MIT. Web design, knowledge retrieval, image generation, and more.
- [black-forest-labs/skills](https://github.com/black-forest-labs/skills) — MIT. Official FLUX image/video generation prompting and API patterns.
- [DojoCodingLabs/remotion-superpowers](https://github.com/DojoCodingLabs/remotion-superpowers) — MIT. Remotion video-production skills: voiceovers, music, stock footage, image/video generation.
- [script-repo/producer](https://github.com/script-repo/producer) — MIT. AI music-production agent using an open-source Linux audio toolchain.
- [mulosbron/writing-skills](https://github.com/mulosbron/writing-skills) — no license stated. Creative writing, story-bible continuity, copywriting, editorial review.

## Maps, terrain, and field work

- [jaakla/openmapstack-skills](https://github.com/jaakla/openmapstack-skills) — MIT. Reproducible, validated GIS analysis from authoritative data discovery to interactive maps.
- [Geosophon/SuperGIS-Skills](https://github.com/Geosophon/SuperGIS-Skills) — MIT. Web-map/geospatial visualization skill across many libraries and examples.
- [TerraLabAI/geoai-skills](https://github.com/TerraLabAI/geoai-skills) — MIT. CRS/measurements, PyQGIS, Sentinel-2 indices, imagery, geoprocessing, object detection.
- [geolibrerian/gismap](https://github.com/geolibrerian/gismap) — Apache-2.0. Browser GIS with interactive maps, briefings, guided tours, field tasks, LiDAR/3D.

## Quality, security, and shipping

- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — MIT. Multi-phase security audits with independently verified, machine-readable findings.
- [raroque/vibe-security-skill](https://github.com/raroque/vibe-security-skill) — MIT. Audits AI-built apps for common security vulnerabilities.
- [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) — MIT. Web-quality optimization based on Lighthouse and Core Web Vitals.
- [spruikco/fat-agent-skill](https://github.com/spruikco/fat-agent-skill) — MIT. Post-launch website QA: SEO, security, accessibility, performance.
- [Capta1nRaj/goshipit](https://github.com/Capta1nRaj/goshipit) — Apache-2.0. Pre-deploy codebase audit across many categories.
- [Trystan-SA/product-engineer-skills](https://github.com/Trystan-SA/product-engineer-skills) — MIT. UX-budget testing, adoption planning, analytics instrumentation.

## Life admin and future-useful

- [Paramchoudhary/ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills) — MIT. Resume optimization, job applications, career development.
- [Illyism/seo-skills](https://github.com/Illyism/seo-skills) — MIT. Technical SEO and search workflows.
- [w31r4/office-artifact-tool](https://github.com/w31r4/office-artifact-tool) — MIT. Document, spreadsheet, presentation, and PDF skills.
- [zwt0204/scribe-md](https://github.com/zwt0204/scribe-md) — MIT. Convert PDF/DOCX/PPTX/EPUB/HTML/spreadsheets into Markdown.
- [jmagar/claude-homelab](https://github.com/jmagar/claude-homelab) — MIT. Homelab agents/commands/hooks/skills: media automation, infrastructure monitoring, document management.
- [miticojo/ha-skill](https://github.com/miticojo/ha-skill) — MIT. Home Assistant automations, dashboards, MCP/AI integration, custom components.
- [bpauli/gccli](https://github.com/bpauli/gccli) — MIT. Garmin Connect CLI for activities, health, workouts, devices, with bundled agent skill.
- [nanobrowser/nanobrowser](https://github.com/nanobrowser/nanobrowser) — Apache-2.0. Open-source AI web-automation agent using a real logged-in browser.

## Meta capabilities: evaluation, memory, orchestration, reliability

- [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) — no license stated. Evolutionary self-improvement for an agent using DSPy and GEPA to optimize skills, prompts, and code.
- [volcengine/MineContext](https://github.com/volcengine/MineContext) — Apache-2.0. Proactive context-aware partner built on context engineering.
- [rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow) — no license stated. Self-correcting memory from user corrections, context engineering, parallel worktrees, agent teams.
- [agentscope-ai/OpenJudge](https://github.com/agentscope-ai/OpenJudge) — Apache-2.0. Unified framework for holistic evaluation and quality rewards.
- [mlflow/mlflow](https://github.com/mlflow/mlflow) — Apache-2.0. Debug, evaluate, monitor, and optimize agents and LLM applications.
- [future-agi/future-agi](https://github.com/future-agi/future-agi) — Apache-2.0. Tracing, evals, simulations, datasets, gateway, and guardrails for agent applications.
- [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) — Apache-2.0. AI red-teaming platform with agent, skills, and MCP scanning plus jailbreak evaluation.
- [openai/swarm](https://github.com/openai/swarm) — MIT. Lightweight multi-agent orchestration patterns: handoffs and routines.
- [VRSEN/agency-swarm](https://github.com/VRSEN/agency-swarm) — MIT. Multi-agent orchestration framework.
- [conductor-oss/conductor](https://github.com/conductor-oss/conductor) — Apache-2.0. Durable, resilient workflow execution for applications and AI agents.
- [AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness) — MIT. Long-horizon computer-use harness preserving task state across extended runs.
- [renzrollon/shippable-skills](https://github.com/renzrollon/shippable-skills) — MIT. Host-neutral agent skills, each linted, evaluated, security-scanned, and install-verified before release.
