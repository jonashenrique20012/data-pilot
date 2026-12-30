# DataPilot

Dashboard interativo de vendas em **Streamlit**, **Pandas** e **Plotly**, combinado com um assistente de perguntas e respostas integrado ao **OpenRouter** (com suporte a *tool calling* e contexto de métricas calculadas).

## Demonstração

### Painel de vendas
![Painel de vendas - indicadores](assets/painel-vendas1.png)
![Painel de vendas - receita mensal](assets/painel-vendas2.png)

### Conversa com os dados
![Conversa com os dados](assets/conversa-dados.png)

## O que o app faz e origem dos dados

- **Pré-processamento (`src/preprocess.py`):** lê os dados brutos em `data/` e gera `data_processed/sales_clean.csv`.
- **Métricas (`src/metrics.py`):** calcula indicadores sobre pedidos concluídos (`receita_total`, `total_pedidos`, `produtos_vendidos`, `clientes_unicos`, `ticket_medio`, `receita_media_por_cliente`, `receita_por_mes`) e `taxa_cancelamento` sobre pedidos distintos.
- **Painel (`src/app.py`):** exibe filtro por categoria na barra lateral, cards de indicadores, gráfico mensal de receita em tema escuro (`.streamlit/config.toml`) e a aba **Conversa com os dados**.

## Instalação, `.env` e execução

1. Crie e ative um ambiente virtual Python e instale as dependências:
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
2. Copie o arquivo de exemplo e configure sua chave:
   ```bash
   copy .env.example .env
   ```
   Edite o `.env` com:
   ```env
   OPENROUTER_API_KEY=sua_chave_aqui
   OPENROUTER_MODEL=openrouter/free
   ```
3. Gere os dados processados (se ainda não existir `data_processed/sales_clean.csv`):
   ```bash
   python -m src.preprocess
   ```
4. Rode a aplicação na raiz do projeto:
   ```bash
   # PowerShell
   $env:PYTHONPATH="."
   streamlit run src/app.py
   ```

## Ferramentas do modelo e melhoria escolhida

Em `src/llm.py`, o agente define ferramentas para consulta estruturada:
- `sales_summary`: consolida indicadores de vendas (incluindo `receita_media_por_cliente`).
- `monthly_revenue`: retorna a receita de pedidos concluídos agrupada por mês.
- `cancellation_rate`: retorna o percentual de cancelamento dos pedidos.
- `average_revenue_per_customer`: retorna a receita média por cliente único em pedidos concluídos.

**Melhoria implementada:** adição da métrica **Receita média por cliente** (`receita_total / clientes_unicos`, distinta do ticket médio por pedido) em `src/metrics.py`, exposição em `src/llm.py` (`TOOLS`, `execute_tool` e `build_data_context`) e exibição em card no `src/app.py`, além do tema escuro em `.streamlit/config.toml`.
