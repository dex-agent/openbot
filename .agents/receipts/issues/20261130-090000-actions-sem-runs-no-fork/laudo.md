# Laudo — Actions sem runs desde 28/11

## Fontes abertas

- `gh api repos/dex-agent/openbot/actions/runs?per_page=3` e `?status=queued|in_progress`.
- `gh run list --commit d0ac440dd|f185c4671`.
- `gh api repos/dex-agent/openbot` (pushed_at, visibility), `actions/permissions`, `actions/workflows`.
- `githubstatus.com` (status e componente Actions).
- Parse YAML dos `.github/workflows/*.yml` do HEAD.

## Autorização e escopo

Revisão de notificações pedida pelo dono; leitura remota. Destino: TRACKER local do openbot. Nenhuma alteração em Actions, segredo ou workflow.

## Deduplicação

- TRACKER do openbot: itens 0001-0005; nenhum sobre ausência de runs.
- O sintoma é distinto do `Check` vermelho (0004) e do webhook vazio (0005): aqui nenhuma run nasce.

## Revisão própria

- A hipótese de YAML inválido foi testada: os workflows parseiam.
- A hipótese de repo desabilitado/arquivado foi testada: `disabled:false`, `archived:false`, `enabled:true`.
- A hipótese de incidente GitHub foi testada: status operacional.
- A hipótese de fila foi testada: `queued=0`, `in_progress=0`.

## Lacunas

Causa desconhecida. Próximo passo é a aba Actions do fork e as configurações de Actions da conta; sem isso, não há como distinguir configuração de incidente silencioso.
