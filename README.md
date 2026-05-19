# Projeto de Agregações com PySpark

Este projeto foi desenvolvido utilizando PySpark com foco em operações de agregação, análise estatística e análise temporal de dados.

O objetivo principal foi praticar conceitos fundamentais utilizados em Engenharia de Dados e Análise de Dados utilizando DataFrames no Apache Spark.

---

# Tecnologias Utilizadas

- Python
- PySpark
- Apache Spark
- Google Colab
- GitHub

---

# Dataset Utilizado

Arquivo utilizado no projeto:

```bash
videos-preparados.snappy.parquet
```

O dataset contém informações relacionadas a vídeos publicados em plataforma digital, incluindo:

- Título
- Visualizações
- Likes
- Interações
- Datas de publicação
- Keywords

---

# Estrutura do Projeto

```bash
projeto-pyspark-agregacoes/
│
├── agregacao.ipynb
├── videos-preparados.snappy.parquet
└── README.md
```

---

# Etapas Desenvolvidas

## Leitura do arquivo parquet
- Importação do dataset utilizando PySpark.

## Agregações realizadas
- Quantidade de registros por Keyword
- Média de Interaction por Keyword
- Maior valor de Interaction por Keyword
- Média e variância de Views
- Média, mínimo e máximo de Views
- Primeiro e último vídeo publicado
- Contagem de títulos totais e únicos
- Quantidade de registros por ano
- Quantidade de registros por ano e mês
- Média acumulativa de Likes ao longo dos anos

---

# Conceitos Praticados

- DataFrames
- groupBy
- agg
- avg
- max
- min
- variance
- countDistinct
- orderBy
- Window Functions
- Manipulação de datas

---

# Objetivo do Projeto

Praticar operações analíticas em grandes volumes de dados utilizando PySpark, simulando tarefas comuns da área de Engenharia e Análise de Dados.

---

# Como Executar

## Instalar PySpark

```bash
pip install pyspark
```

## Executar o notebook

Abra o arquivo:

```bash
agregacao.ipynb
```

no Google Colab ou Jupyter Notebook.

---

# Autor

Bruno Souza

Projeto desenvolvido para prática de PySpark e agregações de dados.
