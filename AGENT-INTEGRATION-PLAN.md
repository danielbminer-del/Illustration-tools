# Agent integration plan

Goal: use outside agents alongside Muse without handing them credentials, private files, or unchecked authority.

## Trial order

Daniel chose 2026-12-05: Nanobrowser first, then Pipecat, then CowAgent. Refly stays a later candidate.

## First four candidates

### CowAgent

- Fit: personal-agent harness with planning, tools, skills, MCP, long-term memory, knowledge base, and self-evolution.
- Route: local, Docker, server, desktop, or mobile deployment.
- First test: run it isolated with a throwaway workspace and no private accounts. Compare its memory and skill-evolution behavior against Muse's skill-review loop.
- Risk: another memory system can drift from Muse's memory. Keep one source of truth.

### Nanobrowser

- Fit: browser automation in the user's own Chrome, with approval before submitting, sending, deleting, or uploading.
- Route: Chrome Web Store extension, own API key or local model.
- First test: a read-only page summary task in a non-sensitive tab.
- Risk: logged-in browser access is powerful. Keep approval gates on and never give it passwords in chat.

### Pipecat

- Fit: realtime voice and multimodal agents, specialist handoffs, parallel fan-out, shared bus.
- Route: Python package, local or distributed processes.
- First test: a local two-specialist voice handoff with no external accounts.
- Risk: voice pipelines need latency and interruption testing before real use.

### Refly

- Fit: stable, atomic, versioned agent skills built from workflows and published to other agents.
- Route: CLI skill install, self-deployment with Docker, REST API.
- First test: export one harmless Muse skill pattern as a versioned workflow and inspect the result.
- Risk: skill installation is instruction import. Review every imported skill before use.

## Ground rules

- Start read-only or in a sandbox.
- No credentials, private files, or account access for a first test.
- One agent at a time, with a named job and a success check.
- Keep Muse's memory as the source of truth unless Daniel chooses otherwise.
- Record what worked, what failed, and what remains untested after each trial.
