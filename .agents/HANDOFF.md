# HANDOFF — OpenBot (fork da casa)

Ultima atualizacao: 2026-11-30

## Estado

- `main` local em `9d4e4dd`; rebaseada sobre `3555ac013` (tag `v0.81.3`), 0 atras e 19 commits da casa a frente (165 commits do upstream absorvidos, sem conflito). Publicacao no fork e GitHub Release logo apos o commit deste registro.
- Instalador `dist-0.81.3/OpenBot-0.81.3-x64.exe` (240.503.595 bytes, sha256 `34eb1055...`) instalado em `%LOCALAPPDATA%\Programs\OpenBot` (versao 0.81.3, hash do exe `4F4F68...` igual ao `win-unpacked`); updater aponta para `dex-agent/openbot`.
- Tetos do picker 2000 (home) / 5000 (por pasta) confirmados na fonte; listagem 729 de 729.
- Teste com o perfil real default: `openbot-app://app/index.html`, titulo OpenBot, logado (agentes listados), print em `.openbot-build/openbot-0.81.3-real-profile.png`; backup do perfil em `.openbot-build/profile-backup-0.81.3`.
- Instalacao do build novo: ok=true; atalhos do Desktop e do Menu Iniciar no app instalado sem argumentos; registro `OpenBot 0.81.3`.
- Residuos travados por handles do ZCode: `dist-0.80.0/win-unpacked` (726 MB), `dist/win-unpacked` e `dist/win-unpacked.tmp`; os instaladores antigos foram para a Lixeira.
- Base da casa no perfil default `%APPDATA%\OpenBot` (migrada de `OpenBot Dev` em 2026-11-26, backup `.openbot-build/backup-default-20261126-082354`); atalhos do Desktop e do Menu Iniciar apontam para o app instalado **sem** `--user-data-dir`.
- Rota remota do perfil default em `openbot`; o celular deve conectar quando o host estiver aberto.

## Proximo passo

1. Confirmar o uso diario no perfil default; se estiver estavel, decidir se a copia `OpenBot Dev` (2,2 GB) sai para a LIXEIRA.
2. O provider DeepSeek pede login no app (banner "E necessario entrar"); nao e a conta OpenBot.
3. Release `v0.81.3-dex.1` publicado com o instalador sem assinatura; para auto-update, resolver assinatura Windows (Azure) — sem assinatura o updater recusa.
4. Revisar a divida antiga do acervo global de notas citaveis (60 findings pre-existentes).

## Retomada

Ler `.agents/ACTIVE.md`, `.agents/GATILHOS-VIVOS.md` e este arquivo; abrir o Trilho `2026-11-24-base-e-build.md`.
