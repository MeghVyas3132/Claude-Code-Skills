# Claude Code Skills

A backup/collection of AI-agent skills gathered from this machine, organized one
folder per skill. Each folder is self-contained and holds that skill's `SKILL.md`
plus any supporting references, scripts, and assets.

## Layout

```
.
├── <skill>/            # Active skills — the design/build set plus tools currently
│                       # installed in ~/.claude/skills
├── _archived/          # Skills that were disabled/removed (~/.claude/skills-removed)
└── _other-tools/       # Skills belonging to other AI agent tools on this machine
    ├── codex/          #   ~/.codex (OpenAI Codex, incl. marketplace plugins)
    ├── claude-marketplace/  # ~/.claude/plugins/marketplaces
    ├── openclaw/       #   ~/.openclaw
    ├── copilot/        #   ~/.copilot
    └── agent/          #   ~/.agent
```

## Contents at a glance

| Section | Count | Notes |
| --- | --- | --- |
| Active (top level) | 40 | Design/frontend skills + installed CLI/security/workflow skills |
| `_archived/` | 33 | Removed skills — mostly 3D / web-animation libraries |
| `_other-tools/codex/` | 677 | Codex + its marketplace plugins (life-science, expo, shopify, …) |
| `_other-tools/claude-marketplace/` | 31 | Claude marketplace plugin skills |
| `_other-tools/openclaw/` | 6 | |
| `_other-tools/copilot/`, `_other-tools/agent/` | 1 each | |

Exact duplicates (e.g. Codex's temp/backup copies) were de-duplicated by content
hash. Heavy runtime artifacts (`node_modules`, nested `.git` repos) were excluded —
only the skill folders themselves are stored here.

## Active skills (top level)

`agent-sandboxes`, `aws-compliance-checker`, `aws-iam-best-practices`,
`aws-secrets-rotation`, `aws-security-audit`, `brainstorming`, `brandkit`,
`brutalist-skill`, `bumblebee`, `caveman`, `codeql`, `composition-patterns`,
`container-security-hardening`, `design-motion-principles`, `gpt-tasteskill`,
`grill-me`, `gsap-scrolltrigger`, `handoff`, `hono`, `image-to-code-skill`,
`imagegen-frontend-mobile`, `imagegen-frontend-web`, `impeccable`,
`minimalist-skill`, `motion-framer`, `owasp-security`, `react-best-practices`,
`redesign-skill`, `sarif-parsing`, `semgrep`, `skill-audit`, `skill-creator`,
`soft-skill`, `stitch-skill`, `systematic-debugging`, `taste-skill`,
`test-driven-development`, `verification-before-completion`,
`web-design-guidelines`, `writing-plans`

## Usage

Any skill folder can be dropped into a Claude skills directory (e.g.
`~/.claude/skills/`) or referenced directly. See each skill's `SKILL.md` for
details. Skills under `_other-tools/` target other agents and are kept here for
archival/reference.

> Note: skills under `_other-tools/` and `_archived/` include third-party content
> authored by others; they are collected here for personal backup/reference.
