---
id: ISSUE-LOCAL-0005
titulo: Anuncio mobile no Discord falha a cada 30 min no fork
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
receipt: .agents/receipts/issues/20261130-085100-discord-webhook-vazio
---

# Anuncio mobile no Discord falha a cada 30 min no fork

## Problema e impacto

O workflow `Announce mobile release on Discord` roda a cada 30 minutos (cron `17,47 * * * *`) e no fim de cada CI. No fork `dex-agent/openbot`, o segredo `DISCORD_MOBILE_RELEASE_WEBHOOK_URL` está vazio, então o passo `Post on Discord` sai com exit 1. Resultado: dezenas de notificações de falha e um workflow permanentemente vermelho.

## Evidências

Run https://github.com/dex-agent/openbot/actions/runs/46202607019 (2026-11-28T23:38:57Z), log do job `Post on Discord`:

- `DISCORD_MOBILE_RELEASE_WEBHOOK_URL:` (vazio)
- `##[error]Process completed with exit code 1.`

O mesmo padrão aparece nas runs 46172480502, 46130537440, 46094299241, 46049624827 e 46041828279, todas em `d91241c0c`.

## Critérios de aceite

- O workflow fica verde ou `skipped` no fork quando o segredo não existe.
- Nenhuma nova notificação de falha do `Announce mobile release on Discord` em runs consecutivas.
- Se o segredo for configurado, o post é provado uma vez no canal certo.

## Lacunas

Não foi verificado se o fork deve anunciar releases de mobile. A cura pode ser desligar o workflow no fork, adicionar o segredo ou fazer o passo pular quando a variável estiver vazia — decisão do dono.

## Receipt

- [Corpo e laudo](../../receipts/issues/20261130-085100-discord-webhook-vazio/)
