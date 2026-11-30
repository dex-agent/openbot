---
id: ISSUE-LOCAL-0002
titulo: Handles do ZCode travam app.asar e bloqueiam build e limpeza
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
receipt: .agents/receipts/issues/20261130-053800-zcode-handles-travam-app-asar
---

# Handles do ZCode travam app.asar e bloqueiam build e limpeza

## Problema e impacto

O host ZCode mantém handles abertos em `app.asar` de builds antigos e no `electron/dist`. Efeitos medidos em 2026-11-30 no workspace `C:\CodexProjetos\openbot`:

- `bun install --frozen-lockfile` falha no postinstall: `failed to remove existing '\\?\C:\CodexProjetos\openbot\node_modules\electron\dist\resources\default_app.asar': O arquivo já está sendo usado por outro processo. (os error 32)`.
- Renomear `node_modules/electron/dist` para liberar o caminho também é negado (`Permission denied`).
- `dist-0.80.0/win-unpacked` (726 MB), `dist/win-unpacked` e `dist/win-unpacked.tmp` não vão para a Lixeira; a limpeza da receita (R10) fica parcial.

O ciclo 0.81.3 passou com contorno: instalação sem scripts + stamp, build em `dist-0.81.3` e teste com perfil real. O risco é o próximo ciclo repetir o diagnóstico e a limpeza continuar impossível.

## Evidências

`handle64.exe` (Sysinternals, assinatura validada) em 2026-11-30:

- `ZCode.exe pid 7640 handle 1264: ...\dist-0.80.0\win-unpacked\resources\app.asar`
- `ZCode.exe pid 8748 handle 660: ...\dist-0.80.0\win-unpacked\resources\app.asar`
- `ZCode.exe pid 8748 handle 6C4: ...\node_modules\electron\dist\resources\default_app.asar`
- `ZCode.exe pid 8748 handle 720: ...\dist\win-unpacked\resources\app.asar`
- `ZCode.exe pid 8748 handle 574: ...\dist\win-unpacked.tmp\resources\default_app.asar`

Contorno aplicado e documentado na receita v1.0.4 (`WORKFLOW.md`, gotchas): `bun install --frozen-lockfile --ignore-scripts` + `bun scripts/stamp-install.ts`; saída de build em `dist-<versao>`; `dist-*/` no `.gitignore` (commit `7acfbc3e1`).

## Critérios de aceite

- Depois de reiniciar ou atualizar o host, `handle64` não mostra handle em `app.asar` dos diretórios deste repositório.
- `bun install --frozen-lockfile` completa o postinstall sem o contorno.
- `dist-0.80.0`, `dist/win-unpacked` e `dist/win-unpacked.tmp` vão para a Lixeira; sobram `dist/` e `dist-0.81.3/` com a versão atual.
- A receita mantém o gotcha e o contorno para uma recorrência.

## Lacunas

Não foi provado qual componente do ZCode abre o handle (app-server, indexador ou watcher). O host não foi reiniciado nesta janela. Owner do fechamento: host ZCode; reavaliar no próximo reinício e mandar os resíduos para a Lixeira.

## Receipt

- [Corpo e laudo](../../receipts/issues/20261130-053800-zcode-handles-travam-app-asar/)
