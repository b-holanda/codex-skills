# Codex Skills

Local Codex skills for reusable coding workflows and behavior guidance.

This repository stores skills under `.agents/skills/`. Each skill is a self-contained folder with a required `SKILL.md` file and optional supporting resources such as reference guides.

## Skills

| Skill | Purpose |
| --- | --- |
| `branding-strategy` | Create strategic branding for software products and innovation projects, including naming, positioning, value proposition, tone of voice, brand personality, differentiation, and style guide inputs. |
| `innovation-research` | Consolidate research, notes, evidence, hypotheses, risks, and validation gaps into product and brand inputs for software innovation and presentation-layer decisions. |
| `karpathy-guidelines` | Behavioral guidance for careful coding-agent work: avoid overcomplication, make surgical changes, state assumptions, preserve user work, and verify success criteria. |
| `make-mvc-web-service` | Generate or modify MVC web services and server-rendered web applications with models, views, controllers, services, repositories, validation, security, configuration, Docker support, documentation, and tests. |
| `make-mvc-restful-api` | Generate or modify MVC RESTful APIs that return JSON responses, with API controllers, request/response DTOs, services, repositories, validation, JSON error handling, pagination/filtering, auth, docs, Docker support, and tests. |
| `style-guide` | Create practical visual style guides for software brands, frontend applications, product pages, dashboards, and view layers with tokens, components, layouts, and accessibility rules. |

## Repository Layout

```text
.agents/
  skills/
    branding-strategy/
      SKILL.md
    innovation-research/
      SKILL.md
    karpathy-guidelines/
      SKILL.md
    make-mvc-web-service/
      SKILL.md
      references/
    make-mvc-restful-api/
      SKILL.md
      references/
    style-guide/
      SKILL.md
```

## Using These Skills

Use the skill name in a Codex request when you want to force a specific workflow:

```text
Use $karpathy-guidelines while reviewing this change.
Use $innovation-research to consolidate discovery notes into a product brief.
Use $branding-strategy to create a brand strategy for this software product.
Use $style-guide to turn the brand strategy into UI-ready visual guidance.
Use $make-mvc-web-service to scaffold a server-rendered MVC app.
Use $make-mvc-restful-api to scaffold a JSON REST API with MVC structure.
```

Codex can also discover skills from their `SKILL.md` frontmatter when the request matches the skill description.

## Skill Authoring Notes

Each `SKILL.md` should include only the required frontmatter fields:

```yaml
---
name: skill-name
description: Clear trigger description explaining what the skill does and when to use it.
---
```

Keep skill bodies concise and operational. Put detailed supporting material in `references/` so Codex can load it only when needed.

## Validation

Run the skill validator when PyYAML is available:

```powershell
python C:/Users/<username>/.codex/skills/.system/skill-creator/scripts/quick_validate.py .agents/skills/<skill-name>
```

Run a whitespace check before committing:

```powershell
git diff --check
```

If a skill is renamed, use `git add -A` so Git records deleted old paths and new paths together.
