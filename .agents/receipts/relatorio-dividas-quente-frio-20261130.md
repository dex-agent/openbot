# Relatório de dívidas e lacunas — quente x frio

- Data da observação: 2026-11-30 (UTC)
- HEAD na observação: `8041149e5`
- Árvore: limpa exceto `M .agents/UPSTREAM.md` (linha de monitoramento que o dono pediu para não commitar)
- Método: estado quente medido agora (`git`, `handle64`, `code-review-graph doctor`, TRACKER, dist, GitHub API) contra as fontes frias donas (receita, skills, docs, histórico).

## Resumo

- **Bloqueios altos**: CI sem runs (Q01), `Check` vermelho por links (Q02), commit do registry bloqueado (Q09).
- **Dívidas com owner definido**: 12.
- **Lacunas estruturais** (mecanismo ausente): 5.
- **Alinhados**: CRG atual, release com auditoria, TRACKER 0002-0006/0191 registrados, receita v1.0.5.

## Dívidas (ação com owner)

| ID | Dívida | Evidência quente | Fonte fria (owner) | Impacto | Owner | Próxima ação / quando | Sev |
|---|---|---|---|---|---|---|---|
| Q01 | Actions não criam runs no fork desde 28/11 23:57Z | `gh api .../actions/runs`: últimas 3 são `schedule` de 28/11; pushes `f185c4671`/`d0ac440dd` sem run; cron 08:47Z não rodou; API `enabled:true`, workflows `active`, status GitHub OK | `ISSUE-LOCAL-0006` | CI cega; nenhum push recente testado | dono do fork/GitHub | verificar banner da aba Actions e configurações; depois `workflow_dispatch` de prova | P2 (efeito P1) |
| Q02 | `Check` vermelho por `check:doc-links` | run 46040669712, job 140647410664: 3 links quebrados; 13 outros jobs verdes | `ISSUE-LOCAL-0004`; `.agents/TRACKER/issues/0001…:27`; `AGENTS.md:453` | `main` vermelha; PRs herdam | sessão do projeto | criar/delinkar receipts do 0001 e `ESTACIONAMENTO.md`; rodar `bun run check:doc-links` | P2 |
| Q03 | Anúncio mobile no Discord falha a cada 30 min | log 46202607019: `DISCORD_MOBILE_RELEASE_WEBHOOK_URL:` vazio, exit 1; 5+ runs | `ISSUE-LOCAL-0005`; `.github/workflows/mobile-release-announcement.yml` | notificações falsas mascaram CI real | dono do fork | configurar segredo, skip quando vazio ou desligar no fork | P2 |
| Q04 | Handles do host travam `app.asar` e resíduos | `handle64`: ZCode pids 7640/8748; `du`: `dist-0.80.0` 726M, `dist/win-unpacked` 151M, `dist/win-unpacked.tmp` 357M; `bun install` postinstall EBUSY | `ISSUE-LOCAL-0002`; receita v1.0.5 (gotcha) | build/limpeza parcial; ~1,2 GB presos | host ZCode | reiniciar/atualizar o host; mandar resíduos para a Lixeira; remover contorno | P2 |
| Q05 | HANDOFF defasado de novo | HANDOFF: `main` em `9d4e4dd`, 19 commits; HEAD `8041149e5`, `origin/main..HEAD` = 27 | `ISSUE-LOCAL-0003` (classe); HANDOFF | janela fria lê sha errado; a cura da 0003 não impediu recorrência | sessão do projeto | atualizar HANDOFF no próximo fechamento; Q13 é a cura estrutural | P2 |
| Q06 | Linha de monitoramento não commitada | `M .agents/UPSTREAM.md` (2026-11-30T12:00Z) | instrução do dono (sem commit nesta verificação) | estado quente não viaja no clone | dono/sessão | commitar quando o dono liberar, ou manter como efêmero declarado | P3 temporária |
| Q07 | Histórico do 0.80 cita base errada | `.agents/UPSTREAM.md:37` diz base `ee8c9a1cc` (tag `v0.80.0`); tag real = `53ded5570` | histórico do `UPSTREAM.md` | leitura histórica enganosa | sessão do projeto | anotar/corrigir a linha (sem reescrever o fato) | P3 |
| Q08 | Tag do release atrás da main | `v0.81.3-dex.1..HEAD` = 7 commits (docs/tracker/auditoria); release tem 3 assets e notas com a auditoria | tag/release `v0.81.3-dex.1` | tag não contém o receipt da auditoria | sessão do projeto | documentar que o release é foto do código; não mover a tag | P3 |
| Q09 | Commit do registry bloqueado | `0191` com `INDEX.md` modificado e item/receipts untracked; gate `catalogo-frescor` recusou | `ISSUE-LOCAL-0191` (registry); gate do pre-commit | item vive no disco, não no git | registry/dono | pagar o gate (catálogo fresco) e commitar por pathspec | P2 |
| Q10 | Skill do CRG declara stamp antigo | skill `2.4.0+dex.3`; CLI `2.4.0+dex.4`; flags `detect-changes`/`impact`/`query` perderam `--data-dir` | skill `code-review-graph`; índice do projeto já corrigido | referência da skill engana consumidores | registry/governança | pagar o gate de frescor: stamp + referência + `--help` confrontado | P3 |
| Q11 | `lixeira.ps1` sem versionamento | script restaurado em `~/.agents/SCRIPTS/lixeira.ps1`, testado; fora de repo | skill `tools-lixeira` | perda da ferramenta em migração de máquina | casa (owner do script) | versionar o script ou registrar cópia canônica | P3 |
| Q12 | Receita v1.0.5 sem versionamento | `~/.agents/workflow` não é repositório git; só backups `.bak-20261130b` | pacote `rebase-repo-build-release` | edição da receita não viaja nem tem histórico | casa (dono da receita) | versionar o pacote ou declarar backup como fonte | P3 |
| Q13 | Sem gate de consistência quente | 0003 integrada, mas HANDOFF stale de novo; nenhum validador compara HEAD/instalado/release/HANDOFF | lacuna declarada na `ISSUE-LOCAL-0003` | recorrência medida | dono da receita | criar check no fechamento (HEAD, versão instalada, última release, HANDOFF) | P2 |
| Q14 | Build sem assinatura | instalador 0.81.3 unsigned; updater recusa | notas do release; AGENTS | auto-update indisponível; SmartScreen | dono | certificado Windows (Azure) e re-release | P2 |
| Q15 | `ISSUE-LOCAL-0001` (Chrome) aberto e sem receipt | item aberto P2 desde 23/11; links para receipt ausente | TRACKER 0001; Q02 | item sem prova e quebra a CI | sessão/dono | decidir: reconstruir receipt ou fechar com desfecho | P3 |

## Lacunas estruturais (mecanismo ausente)

| ID | Lacuna | Por que importa | Owner | Quando |
|---|---|---|---|---|
| L01 | Nenhum gate compara superfícies quentes (HEAD, versão instalada, release, HANDOFF) | Q05/Q13: a defasagem volta a cada ciclo | dono da receita | próximo ciclo |
| L02 | Nenhum gate prova existência de ferramenta de máquina citada por skill | 0191: ponteiro morto passou despercebido | governança/registry | próximo corte |
| L03 | CRG cobre código, não Markdown/Object Pascal | documentação e Pascal dependem do Graphify/mentoria | dono do CRG | declarado (limite) |
| L04 | CI não roda (`Q01`): nenhuma validação automática desde 27/11 | correções futuras não têm prova de CI | dono do fork | antes do próximo rebase |
| L05 | Release/tag não carrega receipt da auditoria (só as notas citam) | tag antiga não prova o processo; notas sim | dono da receita | decidir se a tag deve apontar para o commit do receipt |

## Alinhados (sem dívida)

- **CRG**: `doctor` = grafo em `978acf0`, HEAD `8041149` — “already holds every file changed since, so it is current”; 12.433 arquivos, 147.776 nós, 884.417 arestas.
- **Release `v0.81.3-dex.1`**: publicado, 3 assets, sha256 confere; notas com “Audit (hot x cold)” e ponteiro para o receipt `8041149e5`.
- **TRACKER**: 0002, 0003, 0004, 0005, 0006 e 0191 registrados com receipts `dex.issue.manifest.v1`; 0003 integrada.
- **Receita**: v1.0.5 com receipt versionado e seção obrigatória no release.
- **Árvore**: só `M .agents/UPSTREAM.md` (Q06, intencional).

## Ordem recomendada

1. **Q01** (Actions) — sem runs, nada abaixo é verificável por CI.
2. **Q02** (links) — devolve o `Check` verde quando a CI voltar.
3. **Q03** (Discord) — corta o ruído de notificações.
4. **Q09** (registry) — paga o gate e commita o 0191.
5. **Q04/Q05** — limpeza dos resíduos e HANDOFF; **Q13** evita a repetição.
