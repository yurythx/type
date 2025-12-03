# Typebot Stack — Projeto e Funcionalidades

## Sumário
- Visão geral
- Arquitetura e serviços
- Funcionalidades
- Configuração (.env)
- Implantação e operação
- Autenticação (Magic Link) e OAuth
- Uploads (MinIO/S3)
- Comandos úteis
- Troubleshooting
- Boas práticas

## Visão Geral
- Stack de automação de chatbots com `Typebot Builder` (edição) e `Typebot Viewer` (execução), integrando banco (`Postgres`), cache (`Redis`) e armazenamento de arquivos (`MinIO` compatível S3).
- Foco em execução local confiável com login por e‑mail e upload de mídias para S3.

## Arquitetura e Serviços
- Banco: `Postgres` (persistência do Typebot).
- Cache: `Redis` (sessões, filas, caching).
- Armazenamento: `MinIO` (API S3) com buckets `typebot` e `typebot/public`.
- Apps: `Typebot Builder` em `http://localhost:8080` e `Typebot Viewer` em `http://localhost:8081`.
- Rede: `typebot-network` compartilhada.

Arquivos relevantes:
- `docker-compose.yml` (definição da stack) em `docker-compose.yml:37–147`.
- `.env` (variáveis de ambiente) em `.env:4–56`.

## Funcionalidades
- Criação e edição de bots (Builder) com suporte a blocos de texto, imagem, mídia, integrações.
- Execução pública/compartilhável (Viewer) com URL de visualização.
- Upload de arquivos/imagens para S3 (MinIO), com acesso público quando necessário.
- Login por e‑mail (Magic Link) via SMTP; suporte opcional a OAuth (Google/GitHub).
- Workspace com privilégios para o e‑mail admin definido.

## Configuração (.env)
Principais variáveis:
- Segurança:
  - `ENCRYPTION_SECRET` 32 caracteres (`.env:4`).
  - `NEXTAUTH_SECRET` aleatório (`.env:5`).
- URLs:
  - `NEXTAUTH_URL=http://localhost:8080` (`.env:11`).
  - `NEXT_PUBLIC_VIEWER_URL=http://localhost:8081` (`.env:12`).
- Admin:
  - `ADMIN_EMAIL=yurythx@gmail.com` (`.env:17`).
- SMTP (Gmail):
  - `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=587`, `SMTP_USER`, `SMTP_PASS` (Senha de Aplicativo) (`.env:26–31`).
  - `EMAIL_FROM=yurythx@gmail.com` (`.env:34`).
- S3/MinIO:
  - `S3_ACCESS_KEY=minio`, `S3_SECRET_KEY`, `S3_BUCKET=typebot` (`.env:46–48`).
  - `S3_ENDPOINT=host.docker.internal` (host puro), `S3_PORT=9004` (`.env:49–50`).
  - `S3_REGION=us-east-1`, `S3_FORCE_PATH_STYLE=true`, `S3_SSL=false` (`.env:51–53`).
- MinIO root:
  - `MINIO_ROOT_USER=minio`, `MINIO_ROOT_PASSWORD=…` (`.env:55–56`).

Bloco comum exporta variáveis para serviços (`docker-compose.yml:16–36`).

## Implantação e Operação
- Subir: `docker compose up -d`.
- Status: `docker compose ps`.
- Acesso:
  - Builder: `http://localhost:8080`.
  - Viewer: `http://localhost:8081`.
  - MinIO API: `http://localhost:9004/minio/health/live` (health).
  - MinIO Console: `http://localhost:9005`.
- Buckets criados automaticamente e abertura de `typebot/public` (`docker-compose.yml:100–111`).

## Autenticação
- Magic Link (padrão):
  - `EMAIL_SERVER` é montado no Builder a partir de `SMTP_*` e `EMAIL_FROM` (`docker-compose.yml:24–26, 125–132`).
  - Fluxo: Sign in with Email → link enviado → login.
  - Gmail: usar `SMTP_PASS` de Senha de Aplicativo.
- OAuth (opcional):
  - Adicionar `GOOGLE_CLIENT_ID/SECRET` e/ou `GITHUB_CLIENT_ID/SECRET` no `.env`.
  - Callbacks: `http://localhost:8080/api/auth/callback/{google|github}`.

## Uploads (MinIO/S3)
- O Builder gera URL presignada (`generateUploadUrl`) usando `S3_ENDPOINT` e `S3_PORT`.
- Requisitos:
  - `S3_ENDPOINT=host.docker.internal` (sem esquema), `S3_PORT=9004`, `S3_REGION=us-east-1` (`.env:49–53`).
  - `S3_FORCE_PATH_STYLE=true`, `S3_SSL=false`.
  - CORS global liberado: `MINIO_API_CORS_ALLOW_ORIGIN="*"` (`docker-compose.yml:85–87`).
  - Buckets `typebot` e `typebot/public` existentes e `public` aberto.
- Validação de upload: inserir imagem no Builder → `generateUploadUrl` retorna `200` → upload concluído.

## Comandos Úteis
- Reiniciar serviços: `docker compose restart typebot-builder`, `docker compose restart minio`.
- Logs:
  - Builder: `docker compose logs typebot-builder --tail=200`.
  - MinIO: `docker compose logs minio --tail=200`.
- Health:
  - `curl http://localhost:9004/minio/health/live`.
  - `curl http://localhost:8081/api/health`.
- `mc` (MinIO Client) exemplos:
  - Listar: `mc ls minio/typebot/public`.
  - Upload público: `mc cp file.txt minio/typebot/public/file.txt`.

## Troubleshooting
- `generateUploadUrl` 500:
  - Endpoint inválido (com `http://`): usar host puro e a porta em `S3_PORT` (`.env:49–50`).
  - Região ausente: definir `S3_REGION=us-east-1` (`.env:53`, `docker-compose.yml:21–23`).
  - CORS: `MINIO_API_CORS_ALLOW_ORIGIN="*"` (`docker-compose.yml:85–87`).
  - Buckets: criação e abertura de `typebot/public` (`docker-compose.yml:107–111`).
- Provider de e‑mail não aparece na UI:
  - `EMAIL_SERVER`/`EMAIL_FROM` injetados no Builder (`docker-compose.yml:24–26, 125–132`).
  - Reiniciar o Builder após alterar SMTP.
- Magic Link não entrega:
  - Gmail com Senha de Aplicativo, verificar spam.
- `InvalidEndpointError` (MinIO client):
  - Remover esquema do `S3_ENDPOINT` e garantir `S3_PORT`.
- `ERR_NAME_NOT_RESOLVED` no upload:
  - Presign precisa apontar para host resolvível pelo navegador (`host.docker.internal:9004`).

## Boas Práticas
- Produção com TLS e domínio:
  - `NEXTAUTH_URL` com HTTPS via reverse proxy.
  - MinIO atrás de proxy com CORS apropriado; se TLS no S3, usar `S3_SSL=true`.
- Segredos:
  - Não versionar `.env`; usar secrets gerenciados.
  - Desativar `NEXTAUTH_DEBUG` e `DEBUG` em produção.
- Backups:
  - Volumes `db-data` e `s3_data` com snapshots/backup periódicos.

---

Para guias operacionais passo a passo (start/stop/health/backup) e cenários de troubleshooting detalhados, consulte `DEPLOYMENT.md`.
