# Claude Code Agents

Agentes globais para Claude Code — AIOX framework + especialistas customizados.

## Instalação

Copie os arquivos da pasta `agents/` para `~/.claude/agents/`:

```bash
cp agents/*.md ~/.claude/agents/
```

## Agentes disponíveis

### AIOX — Framework de Orquestração

| Agente | Persona | Função |
|--------|---------|--------|
| `@aiox-master` | Orion | Orquestrador mestre — coordena todos os agentes |
| `@aiox-analyst` | Atlas | Pesquisa, brainstorming, análise estratégica |
| `@aiox-architect` | Aria | Arquitetura técnica, análise de impacto |
| `@aiox-dev` | Dex | Implementação de código (YOLO mode) |
| `@aiox-devops` | Gage | Git, CI/CD, push (único autorizado) |
| `@aiox-pm` | Bob | PRDs, roadmap, épicos |
| `@aiox-po` | Pax | Validação de stories, backlog |
| `@aiox-qa` | Quinn | Code review, quality gates, security |
| `@aiox-sm` | River | Criação e expansão de stories |
| `@aiox-ux` | Uma | UI/UX design, design system |
| `@aiox-data-engineer` | Dara | Database, migrations, RLS |

> Adaptados de [SynkraAI/aiox-core](https://github.com/SynkraAI/aiox-core) — hooks e skills externos removidos para uso global.

### Especialistas Customizados

| Agente | Persona | Função |
|--------|---------|--------|
| `@front-specialist` | Vera | Orquestradora front-end + UX/UI — 5 fases com memória persistente |

## Workflow AIOX

```
@aiox-pm     → cria PRD e épicos
@aiox-architect → projeta arquitetura
@aiox-sm     → cria stories detalhadas
@aiox-po     → valida stories
@aiox-dev    → implementa
@aiox-qa     → valida qualidade
@aiox-devops → commit / push / PR
```

## @front-specialist — Workflow de 5 Fases

```
Fase 1 → @aiox-analyst   — Engenharia reversa + regras de negócio
Fase 2 → @aiox-analyst   — P&D via Gemini CLI
Fase 3 → @aiox-architect — Propostas de refatoração
Fase 4 → @aiox-ux        — 3-4 propostas UX/UI (WCAG 2.1 AA)
Fase 5 → Vera direta     — Auditoria HTTP / API / CORS (read-only)
```

Possui **memória persistente** em `docs/front-specialist/.state.json` — retoma de onde parou quando os tokens acabarem.

## Documentação

- [`docs/specs/2026-04-06-front-specialist-design.md`](docs/specs/2026-04-06-front-specialist-design.md) — Spec de design do front-specialist
