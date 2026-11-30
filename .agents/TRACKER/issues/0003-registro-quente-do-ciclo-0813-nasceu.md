---
id: ISSUE-LOCAL-0003
titulo: Registro quente do ciclo 0.81.3 nasceu defasado
status: integrado
prioridade: P3
tipo: tarefa
tags:
  - "#tracker/issue"
  - "#tracker/openbot"
aberto_por: sessao
criado_em: 2026-11-30
atualizado_em: 2026-11-30
origem: sessao
receipt: .agents/receipts/issues/20261130-053900-registro-quente-defasado-0813
vinculos:
  - ISSUE-LOCAL-0002
---

# Registro quente do ciclo 0.81.3 nasceu defasado

## Problema e impacto

O ciclo 0.81.3 terminou com as superfícies quentes contando o estado anterior:

- `HANDOFF.md` dizia `main` em `d4bb765df`, instalador 0.80.0, "25 agentes" e "sem releases"; o estado real era `main` rebaseada em `3555ac013`, instalado 0.81.3, 19 agentes e release `v0.81.3-dex.1` publicado.
- `GATILHOS-VIVOS.md` citava 724/724, `dist/win-unpacked` e terminava no push, sem instalação/limpeza/release.
- A receita v1.0.3 publicava no fork (passo 8) antes de registrar (9) e instalar (10); o registro commitado ficava atrás da publicação e o instalador não entrava no fechamento.

## Evidências

- Commits `6ced62265` (registro 0.81.3) e `f185c4671` (gatilho quente).
- Banco real do perfil default: `projection_agents = 19`, `projection_thread_messages = 1031` (leitura read-only em 2026-11-30).
- Release publicada: https://github.com/dex-agent/openbot/releases/tag/v0.81.3-dex.1 (3 assets; sha256 do instalador `34eb1055...`).
- Receita v1.0.4: passos 8-10 reordenados (teste → instalar/limpar → registrar/commit → publicar) e R12.

## Critérios de aceite

- `HANDOFF`, `UPSTREAM` e `GATILHOS-VIVOS` citam a versão instalada, a release e os resíduos reais do ciclo.
- A receita executa teste → instalar/limpar → registrar/commit → publicar, e o registro cita instalação e limpeza.
- O fechamento não declara "publicado" antes do commit de registro.

## Lacunas

Não existe gate automático que compare as superfícies quentes com a versão instalada e a última release; a próxima execução pode divergir de novo. Owner: dono da receita + sessão do projeto; quando: próximo ciclo de rebase.

## Desfecho

Cura aplicada na mesma janela: HANDOFF/UPSTREAM/GATILHOS promovidos, receita v1.0.4 e R12 registrados. Item integrado no commit `f185c4671`.

## Receipt

- [Corpo e laudo](../../receipts/issues/20261130-053900-registro-quente-defasado-0813/)
