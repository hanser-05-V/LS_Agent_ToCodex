---
name: skill-tree
description: Global skill lookup rule. Before starting ANY task, scan this tree: match Domain → Sub-Domain → specific skill. Use when the user asks which skill to use, needs skill discovery, or is about to start any engineering/planning/writing/review/creative task. Also use when creating/installing new skills — always update the tree, always define trigger conditions. For unclear trigger conditions, discuss with user.
---

# Skill Tree — Global Skill Index + Lookup Rule

## 🔍 Mandatory Lookup Protocol

**Before starting ANY task, execute this lookup sequence:**

```
1. Identify the task domain from these 6 categories:
   → Code Engineering & Architecture
   → Planning & Requirements
   → Thinking & Collaboration
   → Writing & Content
   → Engineering Environment & Tools
   → Conversation & Workflow
   → LS Team (multi-role collaboration)

2. Match sub-domain within the identified domain

3. Select the most specific skill. If multiple match, suggest the best one.

4. If no skill matches: proceed with default behavior. If you're unsure which skill to recommend: tell user.
```

**When creating or installing a new skill:**

```
1. Read new skill's SKILL.md → determine Domain + Sub-Domain
2. Add entry following format: "- **skill-name** — description. Keywords: 'k1', 'k2'"
3. If it creates a new sub-domain, add it
4. Must define clear trigger conditions (when to use). If unclear: DISCUSS WITH USER.
5. If deprecated, move to Section 7 with replacement noted
```

---

## Available Skills by Domain

### 0. LS Team (Multi-Role Collaboration)
- **ls-team** — Multi-role collaboration system. Triggered by `Ls`/`@LS` for full team, or `@角色名` for single role.

### 1. Code Engineering & Architecture

#### 1.1 Design & Architecture
- **codebase-design** — Design deep modules with shared vocabulary. Keywords: "deep module", "seam", "design it twice"
- **domain-modeling** — Build project domain model, produce ADRs and glossary. Keywords: "domain model", "DDD", "ADR"
- **improve-codebase-architecture** — Scan codebase for deepening opportunities. Keywords: "deepen", "improve architecture"
- **prototype** — Build throwaway prototype to answer design question. Keywords: "prototype", "throwaway"
- **architecture-review** — Systematic architecture review report (Claude skill, needs install). Keywords: "architecture review"

#### 1.2 Implementation & Testing
- **implement** — Build features based on PRD or issues. Keywords: "implement", "build"
- **tdd** — Test-driven development: red-green-refactor loop. Keywords: "red-green-refactor", "test-first"
- **test-driven-development** — TDD workflow (alternate implementation). Keywords: "test first", "TDD"

#### 1.3 Review & Diagnosis
- **code-review** — Two-axis review: Standards and Spec. Keywords: "review this branch"
- **diagnosing-bugs** — Systematic diagnosis loop for hard bugs. Keywords: "diagnose", "debug", "crash"
- **resolving-merge-conflicts** — Resolve git merge/rebase conflicts. Keywords: "merge conflict"
- **systematic-debugging** — Four-phase structured debugging. Keywords: "debug", "systematic"
- **requesting-code-review** — Standard code review workflow. Keywords: "code review", "review"
- **grill-me** — Agent grills user to sharpen thinking. Keywords: "grill me"
- **grill-with-docs** — Code review producing ADRs and glossary. Keywords: "grill with ADR", "grill with docs"
- **grilling** — Relentless one-question-at-a-time interview. Keywords: "grill", "stress-test"

#### 1.4 Research & Triage
- **research** — Investigate against high-trust primary sources, save as Markdown. Keywords: "research", "investigate"
- **triage** — Move issues through triage roles, produce agent-ready briefs. Keywords: "triage"
- **ask-matt** — Skill router; ask which skill fits your situation. Keywords: "which skill"
- **framework-deep-dive** — Deep analysis of framework source/architecture. Keywords: "framework", "deep dive"

### 2. Planning & Requirements

#### 2.1 Conversation to PRD
- **to-prd** — Synthesize conversation into PRD, publish to issue tracker. Keywords: "PRD", "write spec"
- **brainstorming** — Creative idea exploration before building. Keywords: "brainstorm", "design", "explore"

#### 2.2 Breakdown & Execution Planning
- **to-issues** — Break plan/PRD into independently-grabbable issues. Keywords: "break down"
- **wayfinder** — Plan huge work as shared investigation map. Keywords: "huge task", "investigation map"
- **loop-me** — Grill about workflow specs, produce workflows/*.md. Keywords: "workflow", "automation"
- **ultraplan** — Deep multi-phase implementation planning. Keywords: "ultraplan", "complex planning"
- **writing-plans** — Multi-step task planning before coding. Keywords: "plan", "multi-step"

#### 2.3 Skill Management
- **find-skills** — Discover and install agent skills. Keywords: "find skill", "install skill"
- **skill-creator** — Create new skills, modify existing ones. Keywords: "create skill", "edit skill"
- **using-superpowers** — Skill discovery and usage guide. Keywords: "superpowers", "skill guide"
- **writing-great-skills** — Reference for writing and editing skills. Keywords: "write skill"

### 3. Thinking & Collaboration

#### 3.1 The Grill Family
- **grilling** — Relentless interview: one question at a time. Keywords: "grill", "stress-test"
- **grill-me** — Reverse trigger: agent grills you. Keywords: "grill me"
- **grill-with-docs** — Grill while producing ADRs and glossary. Keywords: "grill with ADR"

#### 3.2 Learning & Teaching
- **teach** — Teach a new skill or concept. Keywords: "teach me", "learn"

#### 3.3 Session Management
- **handoff** — Compact conversation into handoff document. Keywords: "handoff"
- **claude-handoff** — Hand off to fresh background agent. Keywords: "background agent"
- **wizard** — Generate interactive bash wizard for manual procedures. Keywords: "wizard"

### 4. Writing & Content

#### 4.1 Writing Pipeline (Explore → Exploit)
- **writing-fragments** (Explore) — Mine raw fragments, no structure. Phase 1. Keywords: "fragments"
- **writing-beats** (Exploit) — Assemble into journey of beats. Phase 2. Keywords: "beats", "outline"
- **writing-shape** (Exploit) — Shape into article paragraph by paragraph. Phase 3. Keywords: "article"

#### 4.2 Editing & Knowledge Management
- **edit-article** — Edit articles: restructure, tighten prose. Keywords: "edit", "revise"
- **obsidian-vault** — Search, create, manage Obsidian notes. Keywords: "obsidian", "vault"

### 5. Engineering Environment & Tools

#### 5.1 Repo Setup & Security
- **setup-matt-pocock-skills** — Configure repo for engineering skills. Keywords: "setup", "configure"
- **setup-pre-commit** — Set up Husky pre-commit hooks. Keywords: "pre-commit", "husky"
- **git-guardrails-claude-code** — Block dangerous git commands. Keywords: "git guardrails"

#### 5.2 Migration & Scaffolding
- **migrate-to-shoehorn** — Migrate test files to @total-typescript/shoehorn. Keywords: "shoohorn"
- **scaffold-exercises** — Create exercise directory structures. Keywords: "scaffold"

### 6. Codex-Specific Skills

#### 6.1 System
- **imagegen** — AI image generation and editing. Keywords: "generate image", "edit image"
- **openai-docs** — OpenAI official documentation search. Keywords: "OpenAI docs", "API reference"
- **plugin-creator** — Create Codex plugin scaffolding. Keywords: "create plugin"
- **skill-installer** — Install skills from GitHub repos. Keywords: "install skill"

#### 6.2 Windows
- **codex-windows-fast-patch** — Windows Codex Desktop repair and patching. Keywords: "patch", "repair"

### 7. Deprecated Skills

| Skill | Former Purpose | Replacement |
|---|---|---|
| design-an-interface | Generate multiple interface designs | codebase-design + prototype |
| qa | Interactive QA session | Manual + triage |
| request-refactor-plan | Create detailed refactor plan | codebase-design + to-issues |
| ubiquitous-language | Extract DDD glossary | domain-modeling |

---

## Quick Reference

| I want to... | Use |
|---|---|
| Explore new requirements | ask-matt → wayfinder → grilling |
| Write requirements doc | to-prd |
| Design module interface | codebase-design → prototype |
| Break into executable issues | to-issues |
| Start coding | implement / tdd |
| Review code | code-review / grill-me |
| Diagnose a bug | diagnosing-bugs / systematic-debugging |
| Research a topic | research |
| Sharpen my idea | grill-me / grilling |
| Write an article | writing-fragments → writing-beats → writing-shape |
| Configure new repo | setup-matt-pocock-skills → setup-pre-commit |
| Plan a huge task | wayfinder / ultraplan |
| Design workflow automation | loop-me |
| Hand off conversation | handoff / claude-handoff |
| Multi-role collaboration | ls-team (`@LS`) |
| Generate images | imagegen |
| Create a Codex skill | skill-creator |
| Install skills from GitHub | skill-installer |
