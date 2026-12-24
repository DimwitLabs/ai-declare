[![AI-DECLARATION: copilot](https://img.shields.io/badge/䷼%20AI--DECLARATION-copilot-fee2e2?labelColor=fee2e2)](https://ai-declaration.md)
[![Dimwit Pledge](https://dimwit.me/pledge.svg)](https://dimwit.me/pledge)

# ai-declare

A skill for coding agents to declare AI usage transparency via the [DimwitLabs AI-DECLARATION.md](https://ai-declaration.md) spec.

> [!NOTE]
> This project is backed by the [Dimwit Pledge](https://dimwit.me/pledge).

## Motivation

Disclosing your AI usage helps others to understand your open source contribution better and more effectively.

## Installation

In Claude Code, with the Dimwittery plugin, which brings the other Dimwit skills too:

```
/plugin marketplace add DimwitLabs/Dimwittery
/plugin install dimwittery@dimwittery
```

For other agents, clone the repository and copy its `ai-declare` folder into your agent's skills directory:

```bash
git clone https://github.com/DimwitLabs/ai-declare.git

# pi
cp -r ai-declare/ai-declare ~/.pi/agent/skills/

# Claude Code
cp -r ai-declare/ai-declare ~/.claude/skills/

# Codex
cp -r ai-declare/ai-declare ~/.codex/skills/
```

## Usage

```
/ai-declare copilot   # declare at `copilot` level
/ai-declare           # let the agent guide you through the declaration
```

The skill creates/updates `AI-DECLARATION.md` and adds a badge to your `README.md`, then validates the result against the [spec API](https://ai-declaration.md/api/) so mistakes are caught rather than shipped.

### What leaves your machine

The skill talks to the [AI-DECLARATION.md API](https://ai-declaration.md/api/), which Dimwit runs. It fetches the spec's versions, levels and processes, then sends the `AI-DECLARATION.md` file it just wrote to be validated. The API checks the text and returns the result without storing it. Nothing else is sent.

### Levels

| Level | Meaning |
|-------|---------|
| `none` | Human acts on the task alone with no AI involvement. |
| `hint` | Human acts on the task and the AI surfaces suggestions passively. |
| `assist` | Human prompts and the AI acts on a part of the task. |
| `pair` | Human prompts as both human and AI both act on the task equally; Human understands internals clearly. |
| `copilot` | Human prompts and AI acts on the whole task, prompting the Human for permission or clarification. |
| `auto` | Human prompts and AI acts autonomously bringing the task to completion. |

## Reference

- [AI-DECLARATION.md spec](https://ai-declaration.md)
- [Spec repo](https://github.com/DimwitLabs/AI-DECLARATION.md)

## Credit

The [AI-DECLARATION.md](https://ai-declaration.md) spec is Dimwit's own. [Yujia Qiao](https://github.com/yujqiao/ai-declare) wrote the first skill for it, and this repository began as a copy of that. The skill here now works directly with the API.
