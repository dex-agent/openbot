---
id: ISSUE-LOCAL-0004
titulo: check:doc-links quebra o Check da CI na main
status: aberto
prioridade: P2
tipo: bug
tags:
  - "#tracker/issue"
  - "#tracker/openbot"
aberto_por: sessao
criado_em: 2026-11-30
atualizado_em: 2026-11-30
origem: sessao
receipt: .agents/receipts/issues/20261130-085000-check-doc-links-quebrado
---

# check:doc-links quebra o Check da CI na main

## Problema e impacto

O job `Check` da CI falha na `main` desde o push do 0.80.0 (`d91241c0c`, run 46040669712) por três links Markdown quebrados, todos em arquivos da casa. Os outros 13 jobs passam. A `main` fica vermelha e qualquer PR futuro herda o vermelho.

## Evidências

Run https://github.com/dex-agent/openbot/actions/runs/46040669712, job `Check` (id 140647410664):

- `.agents/TRACKER/issues/0001-autorizar-perfil-externo-do-chrome.md:27` aponta para `../../receipts/issues/20261123-162251-chrome-compartilhado/laudo.md` e `corpo-issue.md`; o diretório `.agents/receipts/issues/20261123-162251-chrome-compartilhado/` não existe.
- `AGENTS.md:453` aponta para `.agents/ESTACIONAMENTO.md`; o arquivo não existe.

## Critérios de aceite

- `bun run check:doc-links` sai 0 no HEAD.
- O job `Check` fica verde na `main`.
- Ou o receipt do item 0001 é preservado/reconstruído com laudo honesto, ou o link deixa de existir; o mesmo para o `ESTACIONAMENTO.md` no `AGENTS.md`.

## Lacunas

O receipt original do 0001 não está no disco; reconstruir exige declarar que é reconstrução. Sem decisão sobre criar `ESTACIONAMENTO.md` ou remover o ponteiro do `AGENTS.md`.

## Receipt

- [Corpo e laudo](../../receipts/issues/20261130-085000-check-doc-links-quebrado/)
