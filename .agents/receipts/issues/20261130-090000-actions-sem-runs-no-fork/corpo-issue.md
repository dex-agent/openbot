# Actions não criam runs no fork desde 28/11

## Problema e impacto

O fork `dex-agent/openbot` recebe pushes, mas o GitHub não cria nenhuma execução de workflow desde 2026-11-28T23:57:57Z. Os pushes de hoje (`f185c4671` e `d0ac440dd`, `pushed_at` 08:40Z) não geraram runs de `push`, e o cron do anúncio mobile (`17,47 * * * *`) não rodou às 08:47Z. Não há runs `queued` nem `in_progress`.

Impacto: a CI está cega. O `Check` vermelho de 11-27 é a última fotografia real, e qualquer push novo fica sem teste.

## Evidências

- `gh api repos/dex-agent/openbot/actions/runs?per_page=3`: últimas runs são de 2026-11-28T23:57Z, 23:44Z e 23:38Z, todas `schedule` em `d91241c0c`.
- `gh run list --commit d0ac440dd` e `--commit f185c4671`: vazio.
- `gh api repos/dex-agent/openbot` → `pushed_at: 2026-11-30T08:40:40Z`, `visibility: public`, `archived: false`, `disabled: false`.
- `gh api repos/dex-agent/openbot/actions/permissions` → `enabled: true`, `allowed_actions: all`.
- Workflow `CI` (id 426308417) → `state: active`; `updated_at: 2026-11-21`.
- `https://www.githubstatus.com/api/v2/status.json` → `All Systems Operational`; Actions `operational`.
- YAML dos workflows parseia sem erro no HEAD.

## Critérios de aceite

- Um push novo ou `workflow_dispatch` cria uma run no fork.
- O cron volta a rodar nos minutos `:17` e `:47`.
- A causa raiz fica registrada (configuração do repo/conta ou incidente GitHub), com a evidência da aba Actions.

## Lacunas

Causa não identificada. O API diz Actions habilitado e workflows ativos, mas nenhuma run nasce; verificar o banner da aba Actions (billing/política) e as configurações de Actions do fork. Owner: dono do fork/GitHub; quando: antes do próximo ciclo de rebase.
