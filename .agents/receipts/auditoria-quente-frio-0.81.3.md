# Auditoria quente x frio — ciclo 0.81.3

Receita: `rebase-repo-build-release` v1.0.4, passo 11 + R11.
Ciclo: rebase em `3555ac013` (upstream `v0.81.3`), build `dist-0.81.3`, instalação 0.81.3, release `v0.81.3-dex.1`.
Data: 2026-11-30.

## Tabela

| Decisão | Evidência quente | Fonte fria | Veredito | Ação |
|---|---|---|---|---|
| Delta | `3555ac013`, 165 commits, 19 da casa | receita passo 2 | alinhado | — |
| Rebase | 0 atrás; `6ced62265` → `f185c4671` | histórico upstream | alinhado | — |
| Dependências | postinstall EBUSY em `node_modules/electron/dist` | receita passo 4 | stale | gotcha na v1.0.4 (`--ignore-scripts` + stamp) |
| Build | `dist-0.81.3` (dist antigo travado) | receita passo 5 (`dist:win`) | stale | saída por versão documentada |
| Artefato | sha256, asar, owner, 729/729 | receita passo 6 | alinhado | — |
| Teste real | print lido, logado | receita passo 7 | alinhado | — |
| Ordem | teste → instalar → registrar → push → release | receita v1.0.3 (publish antes de instalar) | stale | receita v1.0.4, R12 |
| Instalação | 0.81.3, hash igual, atalhos estáveis | R10 | alinhado | — |
| Limpeza | instaladores 0.80 na Lixeira | R10 | parcial | resíduo de 726 MB travado por handle do host; repetir após reiniciar |
| Release | publicado, 3 assets, digest confere | HANDOFF "sem releases" | stale | HANDOFF/GATILHOS atualizados |
| Lixeira | `lixeira.ps1` ausente | AGENTS global + skill `tools-lixeira` | stale | script restaurado e testado |
| HANDOFF | 19 agentes / 1.031 mensagens | HANDOFF "25 agentes" | stale | atualizado |

## Meta-análise

- **Princípios**: o teste com perfil real provou conteúdo (print + CDP), não só exit code; o fechamento do app passou a usar `$auto-piloto close` após correção do dono.
- **Causa raiz**: os locks são handles do host (ZCode), não do OpenBot; contorno documentado e resíduo declarado, sem force-kill no host.
- **Lapidação**: receita v1.0.4 (ordem real + gotchas), `lixeira.ps1` restaurado, HANDOFF e GATILHOS promovidos.
- **Lacuna**: a tabela não estava em artefato versionado; este receipt corrige isso e é citado nas notas do release.
