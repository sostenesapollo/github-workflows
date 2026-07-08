# github-workflows

Workflows reutilizáveis para CI/CD dos projetos (tunells, giftsqr, findclientsapp, etc.).

## Workflows

### `docker-coolify-deploy.yml`

Build Docker → push GHCR → cleanup de tags antigas → deploy no Coolify + **notificações com resumo do push** (ntfy + WhatsApp via Evolution).

No início do job o workflow analisa o range do push (`before..sha`): commits, `git diff --stat`, lista de arquivos e pastas mais atingidas. Esse resumo vai para:

1. **ntfy** (`NTFY_URL`) — na abertura do push, no build OK/falha e no deploy OK/falha  
2. **WhatsApp** (Evolution) — no resumo do push e em falhas/OK de deploy (quando configurado)

## Uso em um projeto

```yaml
name: Build & Push Docker

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: docker-build-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: sostenesapollo/github-workflows/.github/workflows/docker-coolify-deploy.yml@v2
    permissions:
      contents: read
      packages: write
    with:
      app_name: Meu App
      repo_name: meu-repo
      deploy_branch: main
      coolify_deploy_uuid: xxxxxxxxxxxxxxxxxxxxxxxx
    secrets:
      COOLIFY_TOKEN: ${{ secrets.COOLIFY_TOKEN }}
      COOLIFY_API_URL: ${{ secrets.COOLIFY_API_URL }}
      NTFY_URL: ${{ secrets.NTFY_URL }}
      PRODUCTION_ENV: ${{ secrets.PRODUCTION_ENV }}
      EVOLUTION_API_URL: ${{ secrets.EVOLUTION_API_URL }}
      EVOLUTION_API_KEY: ${{ secrets.EVOLUTION_API_KEY }}
      WHATSAPP_NOTIFY_NUMBER: ${{ secrets.WHATSAPP_NOTIFY_NUMBER }}
```

Alternativa: `secrets: inherit` se os secrets estiverem no repo/org com os mesmos nomes.

## Secrets

| Secret | Obrigatório | Descrição |
|--------|-------------|-----------|
| `COOLIFY_TOKEN` | Para deploy | Token da API Coolify |
| `COOLIFY_API_URL` | Para deploy | URL da API de deploy |
| `NTFY_URL` | Para ntfy | URL completa do tópico (ex. `https://ntfy.sh/sostenes_alertas`) |
| `PRODUCTION_ENV` | Opcional | Conteúdo do `.env.production` para o build |
| `EVOLUTION_API_URL` | Para WhatsApp | URL completa `…/message/sendText/<instance>` |
| `EVOLUTION_API_KEY` | Para WhatsApp | Header `apikey` da Evolution |
| `WHATSAPP_NOTIFY_NUMBER` | Para WhatsApp | Seu número E.164 sem `+` (ex. `5599988284904`) |

**Dica:** coloque `COOLIFY_TOKEN`, `COOLIFY_API_URL`, `NTFY_URL`, `EVOLUTION_*` e `WHATSAPP_NOTIFY_NUMBER` como secrets de **organização** (ou no repo `github-workflows` não ajuda — precisa estar em cada app caller, ou usar org + `secrets: inherit`).

## Inputs opcionais

| Input | Default | Descrição |
|-------|---------|-----------|
| `deploy_branch` | `master` | Branch que faz deploy |
| `dockerfile` | `./Dockerfile` | Caminho do Dockerfile |
| `docker_context` | `.` | Contexto do build |
| `create_env_production` | `true` | Gerar `.env.production` no build |
| `platforms` | `linux/amd64` | Plataformas Docker |
| `min_package_versions_to_keep` | `2` | Cleanup GHCR |

## Versionamento

Use `@v2` nos projetos. Ao mudar o workflow central:

```bash
git tag -f v2
git push origin main
git push origin v2 --force
```
