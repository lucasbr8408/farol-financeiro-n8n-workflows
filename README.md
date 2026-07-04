# Farol Financeiro — Workflows n8n

Coleção de workflows [n8n](https://n8n.io) do **Farol Financeiro**, um assistente conversacional de educação financeira operado via WhatsApp, desenvolvido como Trabalho de Conclusão de Curso (Engenharia Mecatrônica — UFCAT) sob o paradigma *Design Science Research*.

O sistema combina IA generativa (Google Gemini 2.5 Flash via Vertex AI) para linguagem natural com processamento determinístico (cálculos financeiros e fluxos de menu) em uma arquitetura *low-code* orquestrada no n8n, com PostgreSQL/Supabase para persistência, Redis para memória conversacional e WAHA (WhatsApp HTTP API) como canal.

> ⚠️ **Segredos removidos.** Estes JSONs foram sanitizados para publicação: chaves, tokens, URLs de projeto e números de telefone reais foram substituídos por *placeholders* (ex.: `YOUR_SUPABASE_ANON_KEY`, `YOUR_PROJECT_REF`, `YOUR_WAHA_API_KEY`, `AUTHORIZED_NUMBER_1`). Configure suas próprias credenciais no n8n antes de usar.

## Workflows

| Arquivo | Nós | Descrição |
|---|---|---|
| `bot-financeiro.json` | 62 | Fluxo principal do chatbot: recebe a mensagem via WAHA, filtra números autorizados, identifica/cria o usuário, classifica a intenção por IA e roteia para os módulos (onboarding, juros, financiamento, comparação de investimentos, glossário, feedback) ou para o agente LLM (Gemini + memória Redis), unificando e enviando a resposta. Expõe ainda webhooks de observabilidade (healthcheck, métricas, SUS stats, export CSV). |
| `alertas-proativos.json` | 24 | Coleta notícias financeiras de portais via RSS a cada 3 h, avalia relevância por IA e envia alertas aos usuários ativos. |
| `envio-noticias.json` | 22 | Curadoria periódica de notícias: leitura de múltiplos feeds RSS, deduplicação, filtro de qualidade por LLM e envio. |
| `dica-diaria.json` | 12 | Envia uma dica financeira diária (cron 8h), evitando reenvio no mesmo dia via coluna `ultima_dica_enviada`. |
| `smoke-cron.json` | 7 | Monitoramento automatizado de integridade (*smoke-test*): checa healthcheck, métricas e SUS stats e alerta o admin em caso de falha. |

## Stack

- **Orquestração:** n8n (self-hosted via Docker)
- **IA:** Google Gemini 2.5 Flash via Vertex AI
- **Banco:** PostgreSQL (Supabase)
- **Memória conversacional:** Redis
- **Canal:** WAHA — WhatsApp HTTP API

## Como usar

1. Importe cada `.json` no seu n8n (*Workflows → Import from File*).
2. Configure as credenciais referenciadas: `Supabase account`, `WAHA account`, `Redis account` e `Google Service Account`.
3. Substitua os *placeholders* (`YOUR_*`, `AUTHORIZED_*`) pelos seus valores reais.
4. Ative o workflow desejado.

## Licença

Uso acadêmico. Sinta-se à vontade para estudar e adaptar.
