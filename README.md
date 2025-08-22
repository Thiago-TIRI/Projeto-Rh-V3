
# Plataforma de Gestão de Currículos — Python (FastAPI)

MVP em **Python** (sem n8n) para ingestão, extração de texto, análise por IA, pontuação (0–100) e persistência no **Supabase**.
Suporta upload interno e webhook de **WhatsApp** (API oficial opcional) e **Z-API** (não-oficial).

## Stack
- FastAPI + Uvicorn
- Supabase (Postgres, Storage, pgvector opcional)
- OpenAI (análise/JSON estruturado; embeddings opcional)
- Unstructured API para extração (com fallback PyPDF2)
- httpx para HTTP, python-dotenv para `.env`

## Como rodar (dev)
1. Python 3.11+
2. `pip install -r requirements.txt`
3. Crie `.env` a partir de `.env.example` e preencha variáveis.
4. `uvicorn app.main:app --reload --port 8000`
5. `GET /health` deve retornar `{ "ok": true }`.

## Endpoints principais
- `POST /api/resumes` — upload interno + análise + gravação no Supabase.
- `POST /api/webhooks/whatsapp` — (opcional) webhook da API oficial do WhatsApp.
- `POST /api/webhooks/zapi` — webhook **Z-API** (não-oficial).
- `GET /api/jobs/{job_id}/matches` — destaques por vaga (ordem por score).

## WhatsApp via Z-API (não-oficial)
- Preencha `ZAPI_BASE_URL`, `ZAPI_INSTANCE_ID` (se necessário) e `ZAPI_TOKEN` no `.env`.
- Aponte o webhook da sua instância Z-API para `POST /api/webhooks/zapi?token=SEU_WEBHOOK_VERIFY_TOKEN`.
- O projeto tenta baixar a mídia a partir de `fileUrl` do evento e aceita texto colado como currículo.

## Deploy (Vercel com Docker)
- Use o `Dockerfile` e `vercel.json` incluídos.
- Configure as variáveis de ambiente no painel (nunca suba `.env`).

## Banco de dados
- Execute `app/db_sql.sql` no Supabase para criar as tabelas iniciais.
- Ajuste RLS/políticas conforme produção.

> Segurança: **nunca** commite segredos (`.env` está ignorado). Rotacione chaves ao ir para produção.


### Observação (Vercel/Render/Railway)
O Dockerfile agora usa a variável de ambiente `$PORT` automaticamente.
