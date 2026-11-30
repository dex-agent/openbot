# check:doc-links quebra o Check da CI na main

## Problema e impacto

O job `Check` da CI falha na `main` desde o push do 0.80.0 (`d91241c0c`, run 46040669712) por três links Markdown quebrados, todos em arquivos da casa. Os outros 13 jobs passam (desktop 1/2 e 2/2, E2E, Surfaces, Storybook, API). Enquanto isso, a `main` do fork fica vermelha e qualquer PR futuro herda o vermelho.

## Evidências

Run https://github.com/dex-agent/openbot/actions/runs/46040669712, job `Check` (id 140647410664):

- `.agents/TRACKER/issues/0001-autorizar-perfil-externo-do-chrome.md:27` aponta para `../../receipts/issues/20261123-162251-chrome-compartilhado/laudo.md` e `corpo-issue.md`; o diretório `.agents/receipts/issues/20261123-162251-chrome-compartilhado/` não existe.
- `AGENTS.md:453` aponta para `.agents/ESTACIONAMENTO.md`; o arquivo não existe (nem `estacionamento.md`).

`bun run check:doc-links` reproduz localmente; os três caminhos foram conferidos com `ls`.

## Critérios de aceite

- `bun run check:doc-links` sai 0 no HEAD.
- O job `Check` fica verde na `main`.
- Ou o receipt do item 0001 é preservado/reconstruído com laudo honesto, ou o link deixa de existir; o mesmo para o `ESTACIONAMENTO.md` no `AGENTS.md`.

## Lacunas

O receipt original do 0001 não está no disco; reconstruir exige declarar que é reconstrução, não o pacote histórico. Sem decisão sobre criar `ESTACIONAMENTO.md` ou remover o ponteiro do `AGENTS.md`.
