# Análise Exploratória e Segmentação de Clientes | Olist

Projeto de análise de dados desenvolvido com Python para investigar o comportamento dos consumidores do e-commerce brasileiro da Olist, identificar padrões de compra e construir uma segmentação de clientes baseada no modelo RFM (Recência, Frequência e Valor Monetário).

O objetivo é transformar dados transacionais em informações que possam apoiar decisões relacionadas à retenção, relacionamento com clientes e estratégias comerciais.

## Objetivos

- Explorar e compreender as bases de dados do e-commerce.
- Investigar a qualidade, consistência e integridade dos dados.
- Analisar comportamento de compra, pagamentos, logística e avaliações.
- Construir variáveis de comportamento dos consumidores.
- Aplicar uma segmentação de clientes baseada em RFM.
- Identificar oportunidades de negócio a partir dos resultados.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Estrutura do projeto

```text
olist-customer-segmentation/
│
├── data/
│   ├── raw/
│   └── processed/
│       └── clientes_rfm.csv
│
├── notebooks/
│   ├── 01_exploracao_inicial_limpo.ipynb
│   ├── 02_preparacao_variaveis.ipynb
│   ├── 03_segmentacao_clientes.ipynb
│   └── 04_exploracao_complementar.ipynb
│
├── .gitignore
├── README.md
└── settings.json
```

## Fonte dos dados

Os dados utilizados são provenientes do conjunto Brazilian E-Commerce Public Dataset by Olist, disponibilizado publicamente no Kaggle.

**Fonte:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

O conjunto reúne informações sobre pedidos, consumidores, produtos, pagamentos, vendedores, entregas e avaliações.

Os arquivos originais devem ser extraídos para a pasta `data/raw/`, mantendo seus nomes originais.

> **Observação:** os arquivos originais não estão versionados neste repositório devido ao seu tamanho. A pasta `data/raw/` deve ser criada localmente após o download e a extração dos dados do Kaggle.

## Etapas da análise

### 1. Exploração inicial dos dados

Arquivo: `01_exploracao_inicial_limpo.ipynb`

Investigação das principais tabelas, incluindo:

- Dimensões e tipos de dados.
- Registros duplicados e identificadores únicos.
- Distribuição geográfica dos consumidores.
- Status dos pedidos e datas de entrega.
- Quantidade de itens por pedido.
- Distribuição de preços e fretes.
- Identificação de possíveis outliers.
- Verificação de correspondência entre pedidos e itens.

Também foram investigadas inconsistências, como pedidos sem itens registrados e pedidos entregues sem data de entrega preenchida.

### 2. Preparação das variáveis

Arquivo: `02_preparacao_variaveis.ipynb`

Construção de uma base analítica no nível de consumidor único, utilizando `customer_unique_id` como identificador.

Foram considerados apenas pedidos com status `delivered`.

As variáveis construídas incluem:

| Variável | Descrição |
|---|---|
| Recência | Dias desde a última compra |
| Frequência | Quantidade de pedidos distintos |
| Valor total | Soma dos valores dos produtos comprados |
| Total de itens | Quantidade de itens adquiridos |
| Ticket médio | Valor total dos produtos dividido pela frequência |
| Estado | Unidade federativa do consumidor |

O resultado foi exportado para `data/processed/clientes_rfm.csv`.

### 3. Segmentação de clientes

Arquivo: `03_segmentacao_clientes.ipynb`

Aplicação do modelo RFM para classificar os consumidores considerando três dimensões:

- **Recência (R):** tempo desde a última compra.
- **Frequência (F):** quantidade de pedidos realizados.
- **Valor Monetário (M):** valor total gasto com produtos.

As pontuações foram combinadas para construir uma classificação baseada em regras de negócio.

A classificação utiliza seis segmentos:

- Recorrentes Ativos
- Recorrentes Antigos
- Recentes de Alto Valor
- Recentes de Menor Gasto
- Antigos de Alto Valor
- Antigos de Baixo Valor

A etapa também apresenta análises gráficas da distribuição dos consumidores e do comportamento financeiro por segmento.

### 4. Exploração complementar

Arquivo: `04_exploracao_complementar.ipynb`

Análises adicionais para ampliar a compreensão do comportamento dos consumidores e da operação do e-commerce:

- Relação entre atrasos de entrega e avaliações.
- Distribuição dos meios de pagamento.
- Comportamento das parcelas e valores pagos.
- Categorias de produtos com maior volume de vendas.
- Comparação de categorias entre consumidores recorrentes e compradores únicos.
- Cuidados com granularidade e relacionamentos entre tabelas.

## Principais resultados

Os resultados abaixo foram obtidos nas execuções registradas nos notebooks.

### Perfil dos consumidores

- 99.441 registros na tabela de clientes.
- 96.096 consumidores únicos na base original.
- 93.358 consumidores na base analítica de pedidos entregues.
- A base utilizada na segmentação RFM contém 93.358 consumidores.
- Na exploração complementar, foram analisados 93.350 consumidores.

Foi observada uma diferença de oito registros entre as populações reportadas. A causa dessa diferença ainda não foi isolada; por isso, os resultados de cada notebook devem ser interpretados considerando sua respectiva população.

### Comportamento de compra

- Aproximadamente 90,06% dos pedidos possuem apenas um item.
- Cerca de 3% dos consumidores analisados realizaram duas ou mais compras.
- A frequência média de compra na base analítica foi de aproximadamente 1,03 pedido por consumidor.

### Logística e satisfação

- 8,11% dos pedidos entregues analisados apresentaram atraso em relação à data estimada.
- Pedidos entregues no prazo apresentaram avaliação média de 4,29.
- Pedidos atrasados apresentaram avaliação média de 2,57.

Os resultados indicam uma associação entre atrasos na entrega e avaliações menores, sem estabelecer uma relação causal.

### Pagamentos

Na distribuição dos registros de pagamento:

- Cartão de crédito representa aproximadamente 73,92%.
- Boleto representa aproximadamente 19,04%.
- A mediana de parcelas é de uma vez.

Esses indicadores descrevem registros de pagamento, que podem apresentar múltiplas ocorrências para um mesmo pedido. Portanto, não representam diretamente a proporção de pedidos ou consumidores.

### Segmentação RFM

A segmentação identificou uma predominância de consumidores com apenas uma compra, indicando uma oportunidade de investigar estratégias de retenção e incentivo à recompra.

Os resultados também permitem diferenciar consumidores recentes e antigos, considerando o valor monetário associado às compras.

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/Pechebiloski/olist-customer-segmentation.git

cd olist-customer-segmentation
```

### 2. Criar um ambiente virtual

Windows:

```bash
py -m venv .venv

.venv\Scripts\activate
```

### 3. Instalar as dependências

```bash
pip install pandas numpy matplotlib seaborn jupyter ipykernel
```

### 4. Preparar os dados

Baixe o conjunto de dados no Kaggle e extraia os arquivos CSV para:

```text
data/raw/
```

### 5. Executar os notebooks

Abra o projeto no VS Code ou Jupyter Notebook e execute os arquivos na seguinte ordem:

1. `01_exploracao_inicial_limpo.ipynb`
2. `02_preparacao_variaveis.ipynb`
3. `03_segmentacao_clientes.ipynb`
4. `04_exploracao_complementar.ipynb`

A execução do segundo notebook gera a base processada utilizada na etapa de segmentação.

## Considerações metodológicas

- A análise principal considera pedidos com status `delivered`.
- O valor monetário utilizado na segmentação considera os preços dos produtos, sem adicionar o frete.
- A recência é calculada em relação ao dia seguinte à última data de compra observada na base analítica.
- Os registros ausentes não são preenchidos artificialmente sem justificativa.
- Tabelas com múltiplos registros por pedido exigem agregação adequada antes de cruzamentos analíticos.
- A segmentação atual utiliza regras de classificação construídas a partir das pontuações RFM, não algoritmos de clustering.
- As análises complementares respeitam a granularidade de cada conjunto de dados, especialmente em tabelas de pagamentos, itens e avaliações.

## Possíveis evoluções

O escopo principal do projeto foi concluído, contemplando a exploração dos dados, a preparação da base analítica, a segmentação RFM e as análises complementares.

Como possibilidades de evolução futura, destacam-se:

- Aprofundar a análise de retenção e recompra.
- Investigar oportunidades comerciais por perfil de consumidor.
- Avaliar indicadores financeiros incluindo diferentes componentes dos pagamentos e custos de frete.
- Desenvolver uma apresentação executiva dos resultados.
- Comparar a segmentação baseada em regras RFM com métodos adicionais, como algoritmos de clustering.

## Sobre o projeto

Projeto independente de estudos e desenvolvimento de portfólio na área de Ciência de Dados e Análise de Dados.

Desenvolvido por **Pechebiloski**.

[GitHub](https://github.com/Pechebiloski) · [LinkedIn](https://www.linkedin.com/in/khethlyn-pechebiloski)
