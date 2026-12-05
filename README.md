# Codex Auto Model Router

[![Validate](https://github.com/orange-the-weak/codex-auto-model-router/actions/workflows/validate.yml/badge.svg)](https://github.com/orange-the-weak/codex-auto-model-router/actions/workflows/validate.yml)

[简体中文](README.zh-CN.md) · [Routing feedback](https://github.com/orange-the-weak/codex-auto-model-router/issues/new?template=routing-feedback.yml) · [Bug report](https://github.com/orange-the-weak/codex-auto-model-router/issues/new?template=bug-report.yml)

## Why development is ending

This is the final planned update. The repository stays available for anyone who wants to use the Router on demand.

I built the Router to save time and usage by selecting a model for each task and delegating when parallel work made sense. GPT-6.2 Sol now covers most of my work at Light or Medium, with a good balance of quality, speed, and usage. Since my Pro allowance increased, I can keep Fast on for most of my work, so switching to a smaller model saves me less. I can also request native subagents directly in the conversation whenever independent work can run in parallel. That leaves too little benefit in maintaining a separate router. [Fast mode](https://learn.chatgpt.com/docs/agent-configuration/speed) · [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## Recommended setup: use GPT-6.2 Sol directly

Use Light for well-scoped work and Medium for tasks that need planning, implementation, and verification. Fast consumes the allowance faster. For parallel work, try “Have subagents review these two modules in parallel and summarize their findings.”

Set these top-level values in your Codex `config.toml`:

```toml
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"
```

## On-demand model ladder

This project's five tiers draw on the official guidance for model roles and starting efforts. [Codex model guide](https://learn.chatgpt.com/docs/models)

| Tier | When to use it |
|---|---|
| GPT-6 Luna / High | Repeatable work with clear checks |
| GPT-6.2 Sol / Light | Small changes and quick checks |
| GPT-6.2 Sol / Medium | Multistep implementation, larger scans, and verification |
| GPT-6 Astra / Light | High ambiguity, coupling, or consequence |
| GPT-6 Astra / Medium | Escalation after a classified reasoning or verification failure on complex work |

Light is `low` in configuration. Automatic Astra escalation is capped at Medium. GPT-6.1 Terra remains available for explicitly scoped visual work, computer use, writing, or focused fixes. See the full [routing matrix](references/routing-profiles.md).

## Optional: install the Router

Invoke the Router explicitly. After installing and restarting Codex, try “$codex-auto-model-router Choose a route for this task.” Skip this section if you only want the fixed model setup above.

```bash
git clone https://github.com/orange-the-weak/codex-auto-model-router.git
cd codex-auto-model-router
./install.sh
```

To install the optional prompt hook, use `./install.sh --install-hook` or `./install.ps1 -InstallHook`. The hook reminds Codex to honor explicit invocation. Review, trust, or disable it with `/hooks`.

## Routing profiles

`balanced` uses GPT-6.2 Sol first for ordinary and complex work. `economy` uses Luna for ordinary work and scans and uses the shared escalation tiers. `quality` starts ordinary work at Sol/medium. The full matrix and decision pipeline live in [routing profiles](references/routing-profiles.md). Existing profile selections and custom overrides are preserved; Plus/Pro policies are not included.

```bash
python3 scripts/router_lite.py profile-show --repository .
python3 scripts/router_lite.py profile-set quality --scope project --repository .
python3 scripts/router_lite.py decide --profile economy --repository .
```

See [routing profiles](references/routing-profiles.md) for global settings, TOML lane overrides, and precedence. Profiles and the optional prompt hook are adapted from [David Soff's contributions](https://github.com/Davidsoff) in PRs #4 and #6.

## Exit for one project

Tell Codex “stop using this Skill in the current project,” or run:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/codex-auto-model-router/scripts/router_lite.py" project-disable --repository .
```

This preserves unrelated settings and adds one managed `[[skills.config]]` entry to the project's `.codex/config.toml`. Router commands stop immediately; restart Codex before the next task so a trusted project can prevent normal Skill loading. The setting applies only to that project and does not change global `~/.codex/config.toml`.

Restore or inspect it with:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/codex-auto-model-router/scripts/router_lite.py" project-enable --repository .
python3 "${CODEX_HOME:-$HOME/.codex}/skills/codex-auto-model-router/scripts/router_lite.py" project-status --repository .
```

`--no-subagents` is different: it disables child agents for one Router command but does not exit the Skill. Project-scoped configuration follows Codex's official [`config.toml` behavior](https://developers.openai.com/codex/config-reference/).

## How it works

Once explicitly invoked, the Router chooses one of three execution paths.

| Path | Behavior |
|---|---|
| Local | Recommend a route, then complete the work in the current coordinator. |
| Tool concurrency | Run independent safe tool or process calls together without creating child agents. |
| Benefit-gated subagents | Automatically delegate, reuse, or use multi-model reasoning when route benefit clearly exceeds bounded overhead. |

There is no model Restore, plan hash, cursor, environment guard, or blocking ledger on the default path. Routing or executor startup failure does not block ordinary work. The legacy strict state machine remains available only when the user explicitly requests strict auditing or replay protection.

Visible routing notices follow the language of the current request. English prompts receive English labels, Chinese prompts receive Chinese labels, and model, effort, and reason values remain unchanged.

When execution stays local despite a different recommendation, the notice gives the concise reason: `main conversation model is fixed; leaf startup cost exceeds expected benefit`. Delegated execution similarly labels the switch reason, so a recommendation is never confused with observed model use. The Skill stores only the English canonical template and translates it to the user's current language at runtime.

The recommendation does not switch the current task's model. A routed leaf is a separate task running the recommended model, not a change to the already-running coordinator. Direct tool concurrency shares the coordinator's model and reasoning effort; it creates no child-agent cards or independent reasoning streams.

Safe direct concurrency includes independent file reads, searches, metadata queries, and tests that do not share build state. Reasoning-dependent calls, overlapping writes, Git mutation, deployment, approvals, and shared simulator, device, or build resources remain serial.

Subagent mode is automatic when route-fit, quality, latency, or resource benefit clearly exceeds bounded startup and aggregation overhead; no additional user permission prompt is required. Users can explicitly disable it with `--no-subagents`. Delegated agents keep bounded lifecycle safeguards: `completed` is terminal, child `task_complete` overrides stale parent `running`, a timeout alone is not a stall, and reuse never crosses user requests.

Before the coordinator's final response, any subagent run stops new dispatch, disables reuse, clears the current-request reuse registry, refreshes the current task tree, interrupts every optional or otherwise unneeded child still genuinely `running`, and refreshes once more. The coordinator finalizes only after every child owned by that request is terminal. This can end current-task children, but Codex exposes no collaboration operation for deleting completed child-agent UI history; historical cards may remain visible and are never reported as cleared.

The CLI enables benefit-gated subagents by default. `--no-subagents` is the explicit opt-out. The legacy `--allow-subagents` flag remains accepted for wrapper compatibility but is not permission and is no longer required. Executor presets are selected automatically only after the benefit gate clears; they are never prewarmed or queued speculatively.

## Evidence and history

The legacy GPT-5.6 policy draws on historical public coding-agent benchmarks. The current five-tier ladder follows the project's model preferences and Codex guidance. Task evidence and user overrides take precedence.

See [benchmark evidence](references/benchmark-evidence.md) and the [machine-readable snapshot](references/benchmark-evidence.json). The snapshot is optional at runtime; missing, invalid, or stale evidence falls back to deterministic rules without blocking work.

Only observed execution is recorded; a recommendation is never written as actual model use. Benefit-gated subagent mode returns a machine-readable spawn contract: an explicit executor type must use `fork_turns="none"`, and a contract mismatch falls back locally without retry. History never becomes a prerequisite for the project result.

## Development

```bash
python3 -m unittest discover -s tests
python3 tests/validate_distribution.py
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for privacy-safe feedback and development guidance.
