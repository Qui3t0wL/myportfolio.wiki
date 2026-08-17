# Portfolio Dashboard — Síntese do Projecto

## Visão Geral

Dashboard de portfolio de investimentos pessoal, correndo em Docker Compose num LXC Proxmox. Replica e melhora um Google Sheets existente, com actualizações dinâmicas de preços e cálculos automáticos.

**Acesso:** apenas local/VPN, sem autenticação.  
**URL:** `http://<ip-lxc>:8080`

---

## Stack Técnica

| Componente | Tecnologia |
|---|---|
| Frontend | React 18 + Recharts + React Router |
| Backend | FastAPI (Python 3.12) |
| Base de dados | PostgreSQL 16 |
| Cache | Redis 7 |
| Reverse proxy | Nginx |
| Containerização | Docker Compose |

---

## Estrutura do Projecto

```
portfolio/
├── docker-compose.yml
├── backend/
│   ├── main.py          # API endpoints + lógica CA
│   ├── portfolio.py     # Motor de cálculo de posições
│   ├── prices.py        # Fetch de preços externos
│   ├── config.py        # Configuração de tickers
│   ├── models.py        # Modelos Pydantic
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── App.jsx              # Router + sidebar + bottom nav
│       ├── PortfolioContext.jsx  # Context global (fetch único)
│       ├── pages/
│       │   ├── Overview.jsx
│       │   ├── ETFs.jsx
│       │   ├── P2P.jsx
│       │   ├── Crypto.jsx
│       │   ├── PPRs.jsx
│       │   ├── Aforro.jsx
│       │   └── Historico.jsx
│       ├── components/Shared.jsx
│       └── hooks/usePortfolio.js
├── nginx/nginx.conf
└── scripts/
    ├── init.sql                  # Schema inicial
    ├── migrate_ca_taxas_v2.sql   # Migração tabela ca_taxas
    └── import_csv.sh
```

---

## Categorias de Activos

### ETFs
- Tickers: `VWCE.DE`, `EUNL.DE`, `L0CK.DE`, `QDVF.DE`
- Preços via **Yahoo Finance API v8** (HTTP directo, sem yfinance)
  - Semáforo de 3 pedidos simultâneos, delay escalonado, retry com backoff
  - Alternância entre `query1` e `query2` para evitar rate limiting
- Cálculo: PE (preço médio de equilíbrio), ganhos realizados/não realizados, variação 24H

### Crypto
- Tickers: `BTC-EUR`, `ETH-EUR`
- Preços via **CoinGecko API** (gratuita, sem chave)

### PPRs
- Tickers: `Optimize PPR Ag S`, `Optimize PPR Ag M`, `Optimize PPR Ag V`, `Stoik PPR`
- Preços via **Yahoo Finance** (tickers Frankfurt `.F`) com fallback para **scraping investing.com**
- URLs investing.com configuradas em `prices.py`

### P2P
- Plataformas: `Bondora`, `ViaInvest`, `PeerBerry`
- **Sem fetch de preços** — valores introduzidos manualmente no histórico
- Tipos de transacção: `P2P` (depósito), `Juro`, `Levantamento`
- Cálculo: investimento total, juros acumulados, valor actual

### Certificados de Aforro (Série E)
- **Fonte primária: tabela de reembolso CTT**
  - URL: `https://appserver2.ctt.pt/feapl/app/open/certaforro/certificadosreembolsoList.jspx?request_locale=pt&serie_Nr=E`
  - Tabela com colunas = mês actual, linhas = mês de subscrição
  - Valor unitário já inclui capitalização trimestral, bonificações e impostos retidos
  - Cálculo: `valor = unidades × valor_unitario_CTT`
- **Fallback: cálculo trimestral manual**
  - Usa tabela `ca_taxas` com taxas históricas por `(mes_subscricao, vigencia_ano, vigencia_mes)`
  - Taxa do PDF IGCP é bruta → capitalização trimestral com retenção 28% IRS
  - Fórmula: `juros_liquidos = valor × (taxa_anual/4/100) × 0.72`
- A página de Aforro indica a fonte activa (CTT ou cálculo)

---

## Tabela `ca_taxas` — Estrutura

A taxa do IGCP **não é global** — depende do mês de subscrição porque os trimestres são desfasados.

```sql
CREATE TABLE ca_taxas (
    mes_subscricao INTEGER,    -- 1-12: mês em que foi subscrito
    vigencia_ano   INTEGER,    -- ano do PDF IGCP
    vigencia_mes   INTEGER,    -- mês do PDF IGCP
    taxa_anual     NUMERIC,    -- taxa em % (já inclui spread + bonificações)
    fonte          VARCHAR,    -- 'histórico', 'manual', 'pdf'
    PRIMARY KEY (mes_subscricao, vigencia_ano, vigencia_mes)
);
```

**Grupos de subscrição** (mesmo ciclo trimestral, mesma taxa):
- **Grupo A**: Jan, Abr, Jul, Out
- **Grupo B**: Fev, Mai, Ago, Nov  
- **Grupo C**: Mar, Jun, Set, Dez

**PDF IGCP:**
- URL: `https://www.igcp.pt/sites/default/files/YYYY-MM/Taxa_Anual_E%2BPP.pdf`
- Publicado no 1º dia útil do mês, mas o URL usa o mês **anterior** (ex: PDF de Nov/2025 → `/2025-10/`)
- Cada PDF publica taxas válidas para **3 meses** (mês actual + 2 seguintes)
- Na UI: botão "Taxas IGCP" → inserir 3 valores (Taxa A, B, C) de uma vez

---

## Tickers Sem Preço Automático

Definidos em `config.py` → `NO_PRICE_TICKERS`:
```python
NO_PRICE_TICKERS = {
    "Bondora", "ViaInvest", "Viainvest", "PeerBerry",  # P2P
    "CA - Série E", "CA - Serie E",                      # Certificados de Aforro
}
```
Apenas `ALL_PRICED_TICKERS` (ETFs + Crypto + PPRs) são enviados para fetch.

---

## Cache

- **Redis** guarda preços por ticker com TTL de 1 hora (`PRICE_CACHE_TTL = 3600`)
- **Portfolio completo** cacheado em `portfolio:result` (mesmo TTL)
- Invalidado automaticamente ao editar/eliminar transacções ou contas bancárias
- Botão "↻ Atualizar" na Overview força refresh completo

---

## Performance

O frontend usa **PortfolioContext** — o fetch ao `/api/portfolio` acontece **uma única vez** ao arrancar a app. Navegar entre páginas é instantâneo. O backend calcula CA e preços em paralelo com `asyncio.gather`.

---

## Histórico de Transacções

**Tipos de acção suportados:**
`Compra`, `Venda`, `P2P`, `Juro`, `Dividendo`, `DRIP`, `SPLIT`, `Levantamento`, `Ajustamento`, `deposito`

**Importação CSV** (formato do Google Sheets):
- Colunas: `Data`, `Ticker`, `Acção`, `Qtd`, `Preço`, `Comissão`, `Total`
- Datas aceites: `MM/DD/YYYY` ou `DD/MM/YYYY`
- Via UI (Histórico → Importar CSV) ou script: `./scripts/import_csv.sh ficheiro.csv`

**Edição inline:** todas as células da tabela de Histórico são editáveis por clique directo. Guardar invalida a cache automaticamente.

---

## Contas Bancárias

Introduzidas manualmente na página de Overview (clique no valor para editar). Guardadas na tabela `manual_accounts`. Incluídas no total do portfolio como "Dinheiro".

---

## Responsividade

- **Desktop:** sidebar lateral fixa
- **Mobile/tablet (< 768px):** sidebar substituída por bottom navigation com ícones
- Colunas menos relevantes das tabelas ocultas em mobile (`.hide-mobile`)
- Grelhas colapsam de 4→2→1 colunas

---

## Operações de Manutenção

```bash
# Rebuild após alterações no frontend
docker compose up -d --build frontend

# Rebuild após alterações no backend
docker compose up -d --build backend

# Forçar refresh de preços
curl -X POST http://localhost:8080/api/prices/refresh

# Limpar cache Redis
docker exec portfolio_redis redis-cli FLUSHALL

# Backup da base de dados
docker exec portfolio_db pg_dump -U portfolio portfolio > backup_$(date +%Y%m%d).sql

# Restore
docker exec -i portfolio_db psql -U portfolio portfolio < backup.sql

# Migração ca_taxas (se já tiveres a BD criada)
docker exec -i portfolio_db psql -U portfolio portfolio < scripts/migrate_ca_taxas_v2.sql
```

---

## Actualizações Mensais (Certificados de Aforro)

1. Abrir o PDF do IGCP: `https://www.igcp.pt/sites/default/files/YYYY-MM/Taxa_Anual_E%2BPP.pdf`  
   (usar mês anterior ao actual no URL)
2. Na app: Aforro → 📋 Taxas IGCP → preencher Taxa A, B, C para o mês do PDF
3. Clicar "✓ Guardar taxas do PDF"
4. A app recalcula automaticamente (ou usar "↓ Testar PDF" para tentar scraping automático)

---

## Problemas Conhecidos e Soluções

| Problema | Causa | Solução |
|---|---|---|
| ETFs sem preço | `fc.yahoo.com` inacessível (yfinance) | Substituído por HTTP directo à API v8 do Yahoo |
| Yahoo 429 | Rate limiting por IP | Semáforo 3 req, delay 0.3s, retry backoff, alternância query1/query2 |
| PPRs sem preço | investing.com anti-bot | Fallback automático após Yahoo Frankfurt |
| `npm ci` falha | Sem `package-lock.json` | Usar `npm install` no Dockerfile |
| CA sem valor na Overview | Cache Redis com dados antigos | `redis-cli FLUSHALL` após deploy |

---

## Código do Repositório

O projecto está no GitHub. Após alterações locais, fazer `git pull` no LXC antes de rebuildar.
