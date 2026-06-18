# iFood - Case Técnico Data Architect

Pipeline de ingestão, transformação e análise dos dados de corridas de Yellow Taxi da cidade de Nova York referentes ao período de Janeiro a Maio de 2023.

---

# Arquitetura da Solução

```text
NYC TLC Trip Data (Parquet)
             │
             ▼
  01_landing_yellow_tripdata
             │
             ▼
workspace.default.raw_yellow_tripdata_2023_XX
             │
             ▼
  02_raw_to_silver_yellow_tripdata
             │
             ▼
workspace.default.silver_yellow_taxi_trip_records
             │
             ▼
  03_silver_to_gold_yellow_tripdata
             │
             ▼
workspace.default.gold_yellow_taxi_trip_records
             │
             ▼
         case_answers
```

A solução foi construída seguindo o conceito de arquitetura em camadas (Raw → Silver → Gold), promovendo rastreabilidade, qualidade dos dados e desacoplamento entre ingestão e consumo analítico.

---

# Tecnologias Utilizadas

* Databricks Community Edition
* PySpark
* SQL
* Delta Lake
* Unity Catalog

---

# Estrutura do Repositório

```text
ifood-case/
├── src/
│   ├── 01_landing_yellow_tripdata.ipynb
│   ├── 02_raw_to_silver_yellow_tripdata.ipynb
│   └── 03_silver_to_gold_yellow_tripdata.ipynb
│
├── analysis/
│   └── case_answers.ipynb
│
├── requirements.txt
└── README.md
```

---

# Como Executar

## Pré-requisitos

* Conta no Databricks Community Edition
* Cluster ativo (Databricks Runtime 13.x ou superior)

---

## Etapa 1 – Ingestão

Execute:

```text
src/01_landing_yellow_tripdata.ipynb
```

Responsabilidades:

* Download automático dos arquivos Parquet da NYC TLC
* Armazenamento dos arquivos em Volume do Unity Catalog
* Criação das tabelas Raw mensais

Tabelas geradas:

```text
workspace.default.raw_yellow_tripdata_2023_01
workspace.default.raw_yellow_tripdata_2023_02
workspace.default.raw_yellow_tripdata_2023_03
workspace.default.raw_yellow_tripdata_2023_04
workspace.default.raw_yellow_tripdata_2023_05
```

---

## Etapa 2 – Consolidação e Qualidade

Execute:

```text
src/02_raw_to_silver_yellow_tripdata.ipynb
```

Responsabilidades:

* Consolidação dos cinco meses de dados
* Padronização dos tipos de dados
* Aplicação das regras de qualidade
* Criação da camada Silver

Tabela gerada:

```text
workspace.default.silver_yellow_taxi_trip_records
```

---

## Etapa 3 – Camada Analítica

Execute:

```text
src/03_silver_to_gold_yellow_tripdata.ipynb
```

Responsabilidades:

* Criação de atributos analíticos
* Enriquecimento dos dados
* Particionamento por mês
* Otimização para consumo analítico

Tabela gerada:

```text
workspace.default.gold_yellow_taxi_trip_records
```

---

## Etapa 4 – Respostas do Case

Execute:

```text
analysis/case_answers.ipynb
```

Responsabilidades:

* Execução das consultas solicitadas
* Geração dos indicadores analíticos

---

# Qualidade dos Dados

Durante o processamento foram aplicadas as seguintes validações:

* `VendorID` não nulo
* `passenger_count > 0`
* `total_amount > 0`
* `pickup_datetime` dentro do período analisado (Jan–Mai/2023)
* `dropoff_datetime > pickup_datetime`

Essas validações garantem que apenas registros válidos sejam promovidos para as camadas analíticas.

---

# Decisões Técnicas

| Decisão               | Escolha                                 | Justificativa                                                                      |
| --------------------- | --------------------------------------- | ---------------------------------------------------------------------------------- |
| Armazenamento         | Delta Lake                              | ACID Transactions, integração nativa com Databricks e suporte à evolução de schema |
| Arquitetura           | Raw → Silver → Gold                     | Separação clara entre ingestão, qualidade e consumo                                |
| Particionamento       | `pickup_month`                          | Redução de leitura em consultas temporais                                          |
| Consolidação          | `unionByName(allowMissingColumns=True)` | Tolerância a diferenças de schema entre arquivos mensais                           |
| Qualidade             | Aplicação de filtros na Silver          | Mantém dados inconsistentes fora das camadas analíticas                            |
| Coluna `source_month` | Rastreabilidade                         | Facilita auditoria e identificação da origem dos dados                             |

---

# Volume Processado

| Métrica               |                  Valor |
| --------------------- | ---------------------: |
| Registros Processados |             15.335.892 |
| Período Analisado     | Janeiro a Maio de 2023 |
| Meses Processados     |                      5 |
| Dias Cobertos         |                    151 |

---

# Resultados

## Média de Valor por Corrida

| Mês | Média por Corrida (USD) | Total de Corridas |
| --- | ----------------------: | ----------------: |
| 1   |                   27.46 |         2.917.219 |
| 2   |                   27.37 |         2.763.745 |
| 3   |                   28.29 |         3.226.500 |
| 4   |                   28.78 |         3.109.452 |
| 5   |                   29.45 |         3.318.976 |

---

## Faturamento Total por Mês

| Mês | Faturamento Total (USD) |
| --- | ----------------------: |
| 1   |           80.116.756,36 |
| 2   |           75.643.267,23 |
| 3   |           91.274.353,62 |
| 4   |           89.503.303,58 |
| 5   |           97.754.853,44 |

---

## Média de Passageiros por Hora – Maio/2023

Principais observações:

* As maiores médias de passageiros por corrida ocorreram entre 1h e 3h da manhã.
* As menores médias ocorreram entre 5h e 6h da manhã.
* O maior volume de corridas foi observado entre 17h e 19h, indicando forte concentração de viagens no horário de pico.

---

# Principais Insights

* Crescimento contínuo do valor médio das corridas ao longo do período analisado (USD 27,46 em janeiro para USD 29,45 em maio).
* Maio apresentou simultaneamente o maior faturamento (~USD 97,7 milhões) e o maior volume de corridas (3,3 milhões).
* A média de passageiros permaneceu relativamente estável ao longo do dia (entre 1,26 e 1,46 passageiros por corrida).
* O volume de corridas apresenta forte comportamento temporal, com concentração no final da tarde.

---

# Evoluções Futuras

Em um ambiente produtivo, a solução poderia ser expandida com:

* Data Quality automatizado utilizando regras e expectativas de qualidade
* Monitoramento e alertas para falhas de processamento
* Orquestração de pipelines com execução incremental
* Controle de acesso baseado em domínio de negócio
* Catálogo de dados e linhagem completa dos ativos
* CI/CD para versionamento e deploy automatizado
* Observabilidade operacional e monitoramento de custos

---

# Fonte dos Dados

NYC TLC Trip Record Data

https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
