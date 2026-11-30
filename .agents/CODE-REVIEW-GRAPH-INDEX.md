# Code review graph — receipt local

LOCALIZADOR: `CRG-LOCAL-STRUCTURAL-GRAPH`
Tags: `#code-review-graph`, `#crg`, `#grafo-estrutural`, `#code-review`, `#impact-radius`

- Repo: `C:\CodexProjetos\openbot`
- Branch: `main`
- Commit: `e21756d88c5c31bc8fe63c4a1d49c3563f4d2bc2` (`e21756d88`)
- Data dir: `.agents/CODE-REVIEW-GRAPH` (banco `graph.db`, coberto pelo `.gitignore` da raiz desde 2026-11-30)
- Arquivos indexados: 12.433
- Nós: 147.776
- Arestas: 884.417
- Linguagens: bash, html, javascript, json, kotlin, nix, python, sql, swift, tsx, typescript, yaml
- Atualizado em: 2026-11-30T07:03:05 (CLI `code-review-graph 2.4.0+dex.4`, update incremental)
- Estado do build: completo (sem aviso `Build state: INCOMPLETE`)

## Consulta

```bash
code-review-graph status --repo . --data-dir .agents/CODE-REVIEW-GRAPH
code-review-graph detect-changes --repo . --brief
code-review-graph impact --repo . --files <paths>
```

No `+dex.4`, `detect-changes`, `impact` e `query` não aceitam `--data-dir` (usam o data dir detectado); `status` e `update` mantêm a flag.

## Refresh

```bash
code-review-graph update --repo . --data-dir .agents/CODE-REVIEW-GRAPH
```

Atualização incremental cobre commit novo. Se o status disser `Build state: INCOMPLETE`, só a reconstrução completa cura:

```bash
code-review-graph build --repo . --data-dir .agents/CODE-REVIEW-GRAPH
```

Um `update` interrompido deixa o banco travado (`database is locked`) para outra execução; espere o processo terminar ou encerre-o antes de reabrir.

## Verificação de cobertura (2026-11-30)

`code-review-graph query file_summary` respondeu `status: ok` para os arquivos-chave:

- `src/backend/home-skills.ts` — 8 nós
- `src/main/skill-folder-discovery.ts` — 1 nó
- `src/backend/migrations/0073-stability-indexes-and-search.ts` — 1 nó
- `packages/ui/src/features/conversation/createChatVirtualizer.ts` — 31 nós
- `scripts/home-skills-listing-e2e.ts` — 1 nó

`code-review-graph doctor` em 2026-11-30: `All good`; grafo schema v15, 12.433 arquivos, `built at HEAD (e21756d)`.

## Limites

- Grafo é foto do commit acima; fonte que mudou sem refresh torna o grafo stale. Regra no gatilho `STALENESS-ARTEFATOS-DERIVADOS` em `.agents/GATILHOS-VIVOS.md`.
- Achado do grafo é pista; fato só depois de abrir código, teste ou documentação viva.
- Não cobre Object Pascal nem Markdown; documentação é eixo do Graphify.
- O update emitiu avisos `Dependent expansion capped` para arquivos de contratos/i18n/logging; é limite do expansor, não estado incompleto.
- Não foram gerados embeddings nem envio de código para provedor externo.
- Pendência de governança: a skill `code-review-graph` declara stamp `2.4.0+dex.3`, mas a CLI instalada é `2.4.0+dex.4`; o gate de frescor do pacote ainda não foi pago.
