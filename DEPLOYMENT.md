# Guia de Implantação e Operação — Stack Typebot

## Visão Geral
- Stack: `Postgres`, `Redis`, `MinIO (S3)`, `Typebot Builder`, `Typebot Viewer`.
- Rede: `typebot-network` (`docker-compose.yml:151–153`).
- Portas: `8080` (Builder), `8081` (Viewer), `9004` (MinIO API), `9005` (MinIO Console).
- Volumes: `db-data`, `redis-data`, `s3_data` (`docker-compose.yml:155–158`).

## Requisitos
- Docker Desktop com Compose v2.
- Portas livres: `8080`, `8081`, `9004`, `9005`.
- Conta de e‑mail com SMTP ativo (recomendado Gmail com Senha de Aplicativo).

## Variáveis de Ambiente
- Segurança:
  - `ENCRYPTION_SECRET` 32 caracteres (`.env:4`).
  - `NEXTAUTH_SECRET` aleatório (`.env:5`).
- URLs:
  - `NEXTAUTH_URL=http://localhost:8080` (`.env:11`).
  - `NEXT_PUBLIC_VIEWER_URL=http://localhost:8081` (`.env:12`).
- Admin:
  - `ADMIN_EMAIL` (`.env:17`).
- SMTP (Gmail):
  - `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (`.env:26–31`).
  - `EMAIL_FROM` (`.env:34`).
- S3/MinIO:
  - `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET` (`.env:46–48`).
  - `S3_ENDPOINT=host.docker.internal` (host puro, sem esquema) (`.env:50`).
  - `S3_PORT=9004`, `S3_REGION=us-east-1` (`.env:49,53`).
  - `S3_FORCE_PATH_STYLE=true`, `S3_SSL=false` (`.env:51–52`).
- MinIO root:
  - `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` (`.env:55–56`).

## Serviços e Configuração
- Comum (Builder/Viewer):
  - S3 e SMTP injetados do `.env` (`docker-compose.yml:16–26`).
  - `NEXTAUTH_DEBUG` e `DEBUG` habilitados para diagnóstico (`docker-compose.yml:27–28`).
- MinIO:
  - API e Console (`docker-compose.yml:81–84`).
  - CORS global: `MINIO_API_CORS_ALLOW_ORIGIN="*"` (`docker-compose.yml:85–87`).
- Buckets automáticos:
  - Criação `typebot` e `typebot/public` e anonimato público (`docker-compose.yml:100–111`).

## Passo a Passo de Implantação
- Subir a stack: `docker compose up -d`.
- Verificar:
  - `docker compose ps` (status).
  - Postgres: `docker exec type-typebot-db-1 psql -U postgres -d typebot -c "SELECT 1;"`.
  - Redis: `docker exec type-typebot-redis-1 redis-cli ping` → `PONG`.
  - MinIO: `curl http://localhost:9004/minio/health/live` → `200`.
- Buckets:
  - `docker run --rm --network type_typebot-network -e MC_HOST_minio="http://minio:$env:MINIO_ROOT_PASSWORD@minio:9000" minio/mc mc ls minio/typebot/public`.
- Acesso:
  - Builder: `http://localhost:8080`.
  - Viewer: `http://localhost:8081`.

## Autenticação
- E‑mail (Magic Link):
  - `EMAIL_SERVER` é montado a partir de `SMTP_*` e `EMAIL_FROM` (`docker-compose.yml:24–26,125–132`).
  - Fluxo: “Sign in with Email” → e‑mail com link para `NEXTAUTH_URL`.
  - Gmail: usar Senha de Aplicativo em `SMTP_PASS`.
- OAuth (opcional):
  - Adicionar `GOOGLE_CLIENT_ID/SECRET` e `GITHUB_CLIENT_ID/SECRET` no `.env`.
  - Callbacks: `http://localhost:8080/api/auth/callback/google|github`.
  - Reiniciar `typebot-builder` após definir.

## Uploads de Arquivos
- Servidor gera URL presignada via `generateUploadUrl`.
- Requisitos para sucesso:
  - `S3_ENDPOINT=host.docker.internal` (sem `http://`), `S3_PORT=9004`, `S3_REGION=us-east-1` (`.env:49–53`).
  - `S3_FORCE_PATH_STYLE=true`, `S3_SSL=false` (`.env:51–52`).
  - CORS global no MinIO (`docker-compose.yml:85–87`).
  - Buckets presentes e `public` aberto (`docker-compose.yml:107–111`).
- Validação:
  - Em DevTools, `POST /api/trpc/generateUploadUrl?batch=1` → `200` com `presignedUrl` usando `host.docker.internal:9004`.
  - Navegador faz `PUT/POST` para MinIO → `200`.

## Operações
- Reiniciar serviços:
  - `docker compose restart typebot-builder`
  - `docker compose restart minio`
- Logs:
  - `docker compose logs typebot-builder --tail=200`
  - `docker compose logs minio --tail=200`
- Health:
  - `curl http://localhost:9004/minio/health/live`
  - `curl http://localhost:8081/api/health`

## Boas Práticas de Produção
- HTTPS e domínio:
  - `NEXTAUTH_URL` com domínio e TLS (reverse proxy).
  - MinIO atrás de proxy com CORS adequado; se usar TLS, `S3_SSL=true`.
- Segredos:
  - Evitar versionar `.env`; usar secrets gerenciados.
  - Desativar `NEXTAUTH_DEBUG` e `DEBUG` em produção.
- Backups:
  - Volumes `db-data` e `s3_data` com snapshots periódicos.

## Troubleshooting
- `generateUploadUrl` 500:
  - Endpoint inválido (com `http://`): usar host puro em `S3_ENDPOINT` (`.env:50`) e porta em `S3_PORT` (`.env:49`).
  - Região ausente: garantir `S3_REGION=us-east-1` (`.env:53`, `docker-compose.yml:21–23`).
  - CORS: `MINIO_API_CORS_ALLOW_ORIGIN="*"` (`docker-compose.yml:85–87`).
  - Buckets: criar e abrir `typebot/public` (`docker-compose.yml:107–111`).
- Provider de e‑mail ausente na UI:
  - `EMAIL_SERVER`/`EMAIL_FROM` injetados no Builder (`docker-compose.yml:24–26,125–132`).
  - Reiniciar Builder após alterar SMTP.
- Magic Link não entrega:
  - Usar Senha de Aplicativo; verificar spam.
- `InvalidEndpointError` (MinIO client):
  - Remover esquema do `S3_ENDPOINT` e definir `S3_PORT`.
- `ERR_NAME_NOT_RESOLVED` no upload:
  - Presign deve apontar para host resolvível pelo browser (`host.docker.internal:9004`).

## Referências
- `.env:11–12, 17, 26–36, 46–56`
- `docker-compose.yml:16–36, 78–96, 100–114, 119–132, 136–147, 151–158`
