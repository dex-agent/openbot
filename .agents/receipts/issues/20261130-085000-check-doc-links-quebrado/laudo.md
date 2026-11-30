# Laudo — links quebrados derrubam o Check da CI

## Fontes abertas

- `gh run view 46040669712 --repo dex-agent/openbot --json jobs` e log do job `Check` (140647410664).
- `ls` de `.agents/receipts/issues/` e `.agents/ESTACIONAMENTO.md`.
- `bun run check:doc-links` (script citado pelo log da CI).

## Autorização e escopo

Revisão de notificações do GitHub pedida pelo dono; diagnóstico read-only. Destino: TRACKER local do openbot.

## Deduplicação

- TRACKER do openbot: itens 0001-0003; nenhum sobre links/CI.
- Barata scan não foi necessária para este achado; a classe é `check:doc-links` e o próprio script enumera os links.

## Revisão própria

- O log mostra os três caminhos e o exit 1; os caminhos foram conferidos no disco.
- Os demais jobs da run estão verdes; o problema é documental, não de código.
- Nenhuma edição foi feita neste diagnóstico.

## Lacunas

Sem decisão do dono sobre reconstruir o receipt do 0001 ou remover os links; sem decisão sobre o `ESTACIONAMENTO.md`.
