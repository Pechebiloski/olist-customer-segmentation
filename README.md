# Análise Exploratória e Segmentação de Clientes — Olist E-commerce

Análise exploratória de dados (EDA) e segmentação comportamental de clientes utilizando o dataset público da Olist (pedidos realizados entre 2016 e 2018 no e-commerce brasileiro).

O objetivo do projeto é mapear o comportamento de compra, identificar perfis de clientes por meio da metodologia RFM (Recência, Frequência e Valor Monetário) e investigar fatores operacionais que impactam a satisfação, como prazos de entrega, formas de pagamento e categorias mais recorrentes.

---

## Estrutura do Projeto

```text
olist-customer-segmentation/
├── data/
│   ├── raw/                  # Arquivos CSV originais da Olist (ignorados no Git)
│   └── processed/            # Bases tratadas e tabela final de clientes RFM
├── notebooks/
│   ├── 01_exploracao_inicial.ipynb       # Visão geral das tabelas, tipos de dados, nulos e granularidade
│   ├── 02_preparacao_dados.ipynb         # Limpeza, tratamento de datas, joins e regras de negócio
│   ├── 03_segmentacao_clientes.ipynb     # Cálculo de métricas RFM e classificação dos perfis de clientes
│   └── 04_exploracao_complementar.ipynb  # Análise de entregas, pagamentos, categorias e avaliações
├── .gitignore
└── README.md