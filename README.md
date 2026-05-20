# Product Debate

An interactive Claude Code skill that creates a three-agent adversarial debate team to pressure-test and refine product ideas. Produces a structured PRD and full debate transcript.

## How It Works

Three agents debate your product idea across up to 10 rounds:

| Agent | Role |
|-------|------|
| **Team Lead** | Moderator. Keeps debate on track, records decisions, writes final PRD and transcript. |
| **Devil's Advocate** | Challenger. Attacks from market, tech, business model, legal, and execution angles. |
| **Product Architect** | Responder. Absorbs criticism to improve the idea. Concedes real flaws, defends what holds up. |

**After every round**, the debate pauses and shows you a summary. You can:
- Say "continue" — next round proceeds
- Give a direction — e.g. "drill deeper into unit economics", "also consider EU market"
- Say "stop" — debate ends immediately and produces the PRD

## Output

Two files saved to your working directory:

- `prd_v1.md` — Structured PRD with problem statement, target users, features, business model, competitive analysis, risks, and decision log
- `debate_transcript.md` — Full round-by-round transcript with DA challenges, PA responses, and TL rulings

## Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- GitHub CLI (`gh`) for installation via marketplace (optional)

### Method 1: Install from Marketplace

```bash
# Add the marketplace (one-time)
claude plugin marketplace add harry720320/product-debate

# Install the skill
claude plugin install product-debate@product-debate-marketplace

# Reload plugins
claude reload-plugins
```

Verify with `claude skills` — look for `product-debate` in the list.

### Method 2: Manual Install

```bash
# Clone to your Claude Code skills directory
git clone https://github.com/harry720320/product-debate.git ~/.claude/skills/product-debate

# Reload plugins
claude reload-plugins
```

### Method 3: Direct Copy

Copy `SKILL.md` to `~/.claude/skills/product-debate/SKILL.md`, then reload plugins.

### Verify Installation

Run `claude skills` and look for `product-debate` in the list. Or simply type:

```
开个团辩论一下我的产品想法：[your idea here]
```

## Usage Examples

### Chinese

```
开团：一个面向中国三四线城市的线上问诊平台，子女可给父母下单，
医生视频看诊开电子处方，药品2小时配送到家。每单抽20%，医生月费制。
```

### English

```
Debate my startup: a B2B SaaS for async standups where team members
record 2-min video updates. AI detects blockers and morale from transcripts.
$8/seat/month. Target: eng teams 50-500 people.
```

The skill auto-detects your language and conducts the entire debate in that language.

## Skill Structure

```
product-debate/
├── SKILL.md    # Skill definition with agent prompts and workflow
└── README.md   # This file
```

## License

MIT
