# Brazilian Government Spending Transparency

## Project overview

State and municipal public expenditure.

## Research or development question

How do spending profiles differ across governments?

## Objectives and proposed methodology

Harmonize fiscal classifications and compare per-capita and budget-share measures.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# **BR Government Spending Transparency**  
**Ferramenta de comparação de gastos públicos entre estados e municípios brasileiros**  

---

## 💰 **Visão Geral**  
Plataforma open-source que permite:  

✅ **Comparar despesas** por ente federativo (estados × municípios)  
✅ **Analisar tendências** temporais (2013-2023)  
✅ **Detectar anomalias** (gastos atípicos, superfaturamento)  
✅ **Visualizar alocação** por função (saúde, educação, infraestrutura)  
✅ **Benchmarking** entre regiões com características similares  

**Dados cobertos**:  
- Execução orçamentária (LOA)  
- Transferências constitucionais (FPM, FPE)  
- Gastos com pessoal e licitações  

---

## 📊 **Fontes Oficiais**  

| Dado | Fonte |  
|------|-------|  
| **Federal** | [SIGA Brasil](https://www12.senado.leg.br/orcamento/sigabrasil), [Portal da Transparência](https://portaltransparencia.gov.br/) |  
| **Estadual** | [Tribunais de Contas Estaduais](https://www.atrcontas.org.br/) |  
| **Municipal** | [Tribunal de Contas da União](https://portal.tcu.gov.br/), [Finbra](https://www.tesourotransparente.gov.br/) |  

---

## 🛠️ **Tecnologias**  

```mermaid
graph TD
    A[Extract<br>(Python+Scrapy)] --> B[Transform<br>(Pandas+Dask)]
    B --> C[Load<br>(PostgreSQL)]
    C --> D[Analyze<br>(Metabase+Python)]
    D --> E[Visualize<br>(Dash+Leaflet)]
```

**Stack técnica**:  
- **Backend**: Python (FastAPI), SQL (Window Functions)  
- **Frontend**: SvelteKit, Plotly.js  
- **Infra**: Docker, Terraform (AWS)  
- **QA**: Great Expectations (validação de dados)  

---

## 📂 **Estrutura do Código**  

```
br-gov-spending/
├── collectors/              # Raspadores de dados
│   ├── federal/
│   └── state/
├── etl/                     # Pipelines de dados
│   ├── spending_cleaning.py
│   └── inflation_adjustment.R
├── app/                     # Aplicação web
│   ├── api/                 # Endpoints REST
│   └── frontend/            # Visualizações
└── docs/
    ├── methodology/         # Metodologia de análise
    └── api.md               # Documentação da API
```

---

## 🚀 **Como Executar**  

### **Opção 1: Docker (recomendado)**  
```bash
docker-compose up --build  # Inicia PostgreSQL + Metabase + API
```

### **Opção 2: Desenvolvimento**  
```bash
python -m pip install -r requirements.txt
python etl/main_pipeline.py --year=2023
streamlit run app/main.py
```

---

## 📈 **Exemplos de Análise**  

1. **Gasto per capita em educação**  
   ```sql
   SELECT 
       municipio,
       (educacao/populacao) AS gasto_per_capita 
   FROM spending 
   WHERE ano = 2022 
   ORDER BY 2 DESC;
   ```

2. **Comparativo regional**  
   ![Dashboard Example](https://i.imgur.com/XYZ1234.png)  

---

## 🤝 **Como Contribuir**  

1. **Adicione novas fontes**:  
   - [ ] Dados de emendas parlamentares  
   - [ ] Licitações por município  

2. **Melhore as visualizações**:  
   - [ ] Mapas de calor por função de gasto  
   - [ ] Gráficos de radar para comparação multidimensional  

3. **Tradução**:  
   - [ ] Versão em espanhol  

---

## ⚖️ **Licença**  
GPL-3.0 - **Uso livre, exigida atribuição e compartilhamento de derivados**  

---

## ✉️ **Contato**  
**Observatório de Gastos Públicos** - transparencia@opengov.org  

🌐 **Acesso Online**: [https://gastos-publicos.org](https://gastos-publicos.org)  

---  

**Dados abertos para um orçamento público mais transparente!** 🇧🇷📉
