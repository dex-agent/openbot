# Laudo — handles do ZCode travam app.asar

## Fontes abertas

- `handle64.exe -nobanner -accepteula` (Sysinternals em `.openbot-build/sysinternals-handle/`), executado em 2026-11-30.
- Saída do `bun install --frozen-lockfile` no mesmo dia (postinstall EBUSY).
- `ls -la dist/ dist-0.80.0/ dist-0.81.3/` e `du -sh dist-0.80.0` (726M).
- Receita `rebase-repo-build-release` v1.0.4 (gotchas novos) e commit `7acfbc3e1` (`.gitignore`).

## Autorização e escopo

Sessão do projeto executando a receita de rebase/build autorizada pelo dono. Destino: TRACKER local offline do openbot. Sem publicação remota.

## Deduplicação

- `grep` no `.agents/TRACKER` do openbot: único item existente é `ISSUE-LOCAL-0001` (perfil do Chrome); sem equivalente.
- Barata scan (`dex-barata-scan`) com raízes `.agents` do openbot, registry e workflow: 57 matches em 29 arquivos; `app\.asar` 22 ocorrências (inclui o gotcha novo e o backup da receita). Classe confirmada — o mecanismo aparece em documentação, não só neste incidente.

## Revisão própria

- O handle pertence ao host, não ao OpenBot: nenhum `OpenBot.exe` estava em execução quando o handle foi medido.
- Não force-kill no host; nenhum dado do perfil real foi tocado.
- O contorno foi provado pelo build 0.81.3, teste com perfil real e instalação.

## Lacunas

Componente exato do ZCode que abre o handle não identificado. Sem teste destrutivo. Reavaliar após reinício do host.
