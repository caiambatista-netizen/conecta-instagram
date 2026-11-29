# Graph Report - conecta-instagram  (2026-11-29)

## Corpus Check
- 26 files · ~13,834 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 5 file(s) not represented in the graph (top: .woff2 3, (none) 2)

## Summary
- 144 nodes · 191 edges · 16 communities (12 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `d1432a6f`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- publicar.py
- ig.py
- ConectaReel.tsx
- metricas.yml
- steps
- publicar.yml
- steps
- modo
- trilha_calma.py
- metricas.py
- Métricas Instagram — 2026-11-23
- Conecta Instagram
- Análise diária — 25/11/2026 (22h)
- log.md
- marca/README.md
- reels/README.md

## God Nodes (most connected - your core abstractions)
1. `chamar()` - 10 edges
2. `publicar()` - 8 edges
3. `steps` - 7 edges
4. `esperar_container()` - 7 edges
5. `SceneView()` - 7 edges
6. `steps` - 6 edges
7. `ErroIG` - 6 edges
8. `main()` - 6 edges
9. `main()` - 5 edges
10. `metricas` - 4 edges

## Surprising Connections (you probably didn't know these)
- `conta_insights()` --calls--> `chamar()`  [EXTRACTED]
  metricas.py → ig.py
- `posts()` --calls--> `chamar()`  [EXTRACTED]
  metricas.py → ig.py
- `main()` --calls--> `perfil()`  [EXTRACTED]
  metricas.py → ig.py
- `main()` --calls--> `publicar()`  [EXTRACTED]
  publicar.py → ig.py

## Import Cycles
- None detected.

## Communities (16 total, 4 thin omitted)

### Community 0 - "publicar.py"
Cohesion: 0.16
Nodes (3): ja_publicados(), main(), registrar()

### Community 1 - "ig.py"
Cohesion: 0.20
Nodes (7): chamar(), ErroIG, esperar_container(), _item(), perfil(), publicar(), token()

### Community 2 - "ConectaReel.tsx"
Cohesion: 0.24
Nodes (10): Bar(), colors(), ConectaReel(), ConectaReelProps, FadeUp(), KineticTitle(), Logo(), Scene (+2 more)

### Community 3 - "metricas.yml"
Cohesion: 0.15
Nodes (12): concurrency, cancel-in-progress, group, env, TZ, name, on, schedule (+4 more)

### Community 4 - "steps"
Cohesion: 0.15
Nodes (13): IG_TOKEN_CONECTA, IG_TOKEN_PESSOAL, jobs, metricas, runs-on, steps, timeout-minutes, env (+5 more)

### Community 5 - "publicar.yml"
Cohesion: 0.15
Nodes (12): concurrency, cancel-in-progress, group, env, TZ, jobs, publicar, name (+4 more)

### Community 6 - "steps"
Cohesion: 0.20
Nodes (10): IG_TOKEN_CONECTA, IG_TOKEN_PESSOAL, steps, env, if, name, run, uses (+2 more)

### Community 7 - "modo"
Cohesion: 0.22
Nodes (9): modo, default, description, required, on, schedule, workflow_dispatch, cron (+1 more)

### Community 8 - "trilha_calma.py"
Cohesion: 0.39
Nodes (4): env(), note(), pad(), piano()

### Community 9 - "metricas.py"
Cohesion: 0.36
Nodes (4): conta_insights(), _dias_atras(), main(), posts()

### Community 10 - "Métricas Instagram — 2026-11-23"
Cohesion: 0.50
Nodes (3): conecta, Métricas Instagram — 2026-11-23, pessoal

### Community 11 - "Conecta Instagram"
Cohesion: 0.50
Nodes (3): Como um post entra na fila, Conecta Instagram, Secrets (Settings → Secrets and variables → Actions)

## Knowledge Gaps
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `publicar` connect `publicar.yml` to `steps`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._
- **Why does `steps` connect `steps` to `publicar.yml`?**
  _High betweenness centrality (0.023) - this node is a cross-community bridge._