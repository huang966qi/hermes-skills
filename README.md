# Hermes Skills

Portable Hermes Agent skills — install by unzipping to the appropriate directory.

## Skills

### 1. novel-swarm

Multi-agent novel writing team with 5 roles collaborating on chapter production.

**Roles:**
- **World Builder** — Establish world rules, geography, magic/tech systems
- **Character Architect** — Design psychological profiles, growth arcs, relationship webs
- **Plot Architect** — Chapter beat sheets, foreshadowing tracking, tension curves
- **Prose Writer** — Write prose with short sentences, zero AI flavor, 1100+ words/chapter
- **Editor-Critic** — Quality gate: AI-flavor scan, consistency check, continuity verification

**Install:**
`ash
unzip novel-swarm.zip -d ~/.hermes/skills/creative/novel-swarm/
`

**Usage:** Load via skill_view(name='novel-swarm') in Hermes Agent.

---

### 2. knowledge-base

Central index for persistent knowledge. Replaces memory limits with file-based storage.

**Topics:**
- Windows troubleshooting (PS5, Python, file encoding)
- Novel writing rules and style guide
- QiAgent project notes
- WebAI2API setup
- WeCom callback config
- Hermes Agent tool tips

**Install:**
`ash
unzip knowledge-base-public.zip -d ~/.hermes/skills/shared/knowledge-base/
`

**Usage:** Load via skill_view(name='knowledge-base'). Files can grow indefinitely — no character limit.

---

## Installation

1. Download the .zip files
2. Unzip to the appropriate directory under ~/.hermes/skills/
3. Restart Hermes Agent or reload skills

## About

Built for Hermes Agent Desktop. Compatible with v0.16+.

GitHub: https://github.com/huang966qi/hermes-skills
