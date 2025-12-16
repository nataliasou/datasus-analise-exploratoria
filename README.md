# 📊 Análise Exploratória de Dados DATASUS

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![DuckDB](https://img.shields.io/badge/DuckDB-Big%20Data-orange.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

Análise exploratória de **1,5 bilhão** de registros de saúde pública do DATASUS usando DuckDB e Google Cloud Platform.

---

## 🎯 Objetivo do Projeto

Explorar padrões temporais, identificar sazonalidade e analisar o impacto da pandemia de COVID-19 em dados de nascimentos/óbitos do sistema público de saúde brasileiro.

---

## 🔍 Principais Descobertas

### 📈 Padrões Temporais
- **Sazonalidade mensal** clara com picos altos e baixos em 2021

### 🦠 Impacto COVID-19
- **Queda abrupta** em abril/2021 (segunda onda da covid)

### 🗺️ Distribuição Geográfica
- **São Paulo** concentra quase metade dos registros de dispensação (44.8%)
- **Disparidade regional** significativa entre Norte e Sudeste
- **SP, MG e RJ** possuem 64.4% da distribuição em todo o país

### 📊 Tendência Geral
- Tendência de maior variabilidade no período da COVID
- Tendência de crescimento estável no período de antes da COVID
- Taxa média de crescimento: ±14% ao ano

---

## 🛠️ Stack Tecnológica

|---------------------------|-------------------------------------|
|        Tecnologia         |                Uso                  |
|---------------------------|-------------------------------------|
| **Python 3.10+**          | Linguagem principal                 |
| **DuckDB**                | Análise eficiente de 1.5B registros |
| **Pandas**                | Manipulação de dados                |
| **Matplotlib/Seaborn**    | Visualizações                       |
| **Google Cloud Platform** | Armazenamento em Cloud Storage      |
|---------------------------|-------------------------------------|

---

## 📁 Estrutura do Projeto

```
datasus-analise-exploratoria/
│
├── notebook_analise_exploratoria.ipynb    # Análise completa
├── requirements.txt                       # Dependências
├── README.md                              # Este arquivo
│
├── dados_datasus.duckdb                   # Banco DuckDB
│
├── outputs/
│   ├── dados_ml/                          # Séries exportadas
│       └── serie_preparada.parquet
```

---

## 📊 Análises Realizadas

### 1. **Análise Descritiva**
- Estatísticas gerais dos 1,5 bilhão de registros
- Exploração da estrutura de dados (33 colunas originais)
- Identificação de valores únicos por campo
- Análise de completude e valores nulos

### 2. **Análise de Qualidade dos Dados**

- Investigação de campos com valores inesperados (PA_ETNIA: 36 valores únicos)
- Verificação de consistência temporal (48 competências)
- Avaliação de completude para uso em modelagem
- Validação de cobertura do período

### 3. **Preparação e Filtragem de Dados **

- Seleção de colunas relevantes para análise
- Redução para 733.320 registros (0,05% do total)
- Conversão de tipos e limpeza de dados

### 4. **Série Temporal de Atendimentos**

- Análise do período 2018-2021 (48 meses)
- Visualização de tendências temporais
- Identificação de padrões e variações
- Agregação mensal de todos os registros
- Identificação de tendências de longo prazo
- Cálculo de médias móveis

### 5. **Análise de Impacto COVID-19**

- Comparação pré/durante pandemia (marco: março/2020)
- Identificação de queda abrupta nos atendimentos
- Análise de recuperação pós-pico da crise
- Documentação do impacto em tratamentos especializados
- Comparação pré/pós COVID-19 (mar/2020)
- Variação percentual média
- Análise de recuperação temporal

### 6. **Preparação para Machine Learning**

- Criação de dataset agregado por mês
- Geração de arquivo serie_preparada.parquet
- Estruturação para modelos de previsão (Prophet)


Dataset final: 48 linhas × 8 colunas
---

## 🚀 Como Executar

### 1️⃣ Clonar o Repositório
```bash
git clone https://github.com/seu-usuario/datasus-analise-exploratoria.git
cd datasus-analise-exploratoria
```

### 2️⃣ Criar Ambiente Virtual
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
```

### 3️⃣ Configurar Acesso aos Dados

**Opção A: Google Cloud Storage**
```bash
# Configurar credenciais
export GOOGLE_APPLICATION_CREDENTIALS="path/to/credentials.json"
```

**Opção B: Dados Locais**
```bash
# Colocar arquivos .parquet em data/raw/
```

### 4️⃣ Executar Notebook
```bash
jupyter notebook notebook_analise_exploratoria.ipynb
```

---

## 💾 Outputs Gerados

### Para Análise
- `outputs/series_temporais/serie_nacional_mensal.parquet`
- `outputs/estatisticas/stats_descritivas.csv`

### Para Modelagem ML
- `outputs/dados_ml/serie_preparada_ml.parquet`
  - Inclui: data, valor, features temporais (mês, ano, covid_flag)
  - **Este arquivo é usado no projeto de modelagem!**

---

## 🔗 Projeto Relacionado

Os dados processados neste projeto alimentam o projeto de **Modelagem Preditiva**:

👉 **[Previsão com Machine Learning - DATASUS](link-para-projeto-2)**

Neste segundo projeto, desenvolvo e comparo múltiplos modelos com diferentes detecções de changepoints de séries temporais (Prophet) para previsão dos dados de saúde pública.

---

## 📝 Metodologia

### Coleta de Dados
- Dados públicos do DATASUS
- Período: 01/2018 até 12/2021
- Total: 1.484.235.367 registros
- Depois dos filtros necessários: 733.320

### Processamento
- **DuckDB** para queries eficientes em big data
- Agregação mensal a nível nacional
- Limpeza e tratamento de valores ausentes

### Análise
- Estatísticas descritivas
- Decomposição de séries temporais
- Comparação pré/pós eventos relevantes
- Detecção de outliers

---

## 🎓 Aprendizados

### Técnicos
- ✅ Trabalhar com big data (1.5B registros) de forma eficiente
- ✅ Usar DuckDB para análise de dados em escala
- ✅ Integração com Google Cloud Platform
- ✅ Análise de séries temporais

### Domínio
- ✅ Padrões em dados de saúde pública brasileira
- ✅ Impacto de eventos externos (pandemia) em séries temporais
- ✅ Importância de análise exploratória antes da modelagem

---

## 📚 Recursos Utilizados

- [Quadros de Saúde](https://github.com/drandreq/quadrosdesaude)
- [DATASUS - Portal de Dados](https://datasus.saude.gov.br/)
- [DuckDB Documentation](https://duckdb.org/docs/)
- [Análise de Séries Temporais - Hyndman](https://otexts.com/fpp3/)

---

## 👤 Autor

**Natália Souza de Jesus**

📧 [natalia-souza@outlook.com](mailto:natalia-souza@outlook.com)  
💼 [LinkedIn](linkedin.com/in/nataliasou)  
🐙 [GitHub](github.com/nataliasou)  


---

<div align="center">

**Se este projeto foi útil, considere deixar uma ⭐!**

</div>

---

**Última atualização:** Dezembro 2025  
**Versão:** 1.0.0
