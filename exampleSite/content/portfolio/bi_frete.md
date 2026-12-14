+++
categories = ["analise-de-dados"]
coders = []
date = 2026-12-13T00:00:00Z
description = "Pipeline de dados em camadas (bronze, silver e gold) no Databricks, com dashboard no Power BI para acompanhar o custo de frete, a volumetria de entrada e saída e o fluxo de pagamento às transportadoras."
image = "/logos/databricks.png"
title = "Databricks + Power BI - Fluxo de Pagamento de Fretes"
type = "post"
[[tech]]
logo = "/logos/databricks.png"
name = "Databricks"
[[tech]]
logo = "/logos/sql.svg"
name = "SQL"
[[tech]]
logo = "/logos/pwb.svg"
name = "Power BI"
+++

> **Nota:** Projeto pessoal de estudo. **Todos os dados são fictícios**, gerados para simular uma extração de ERP (SAP). Nomes de transportadoras e valores não representam nenhuma empresa real.

# Breve contexto

Em operações logísticas de grande porte, o acompanhamento do pagamento de fretes costuma ficar espalhado em planilhas Excel alimentadas por extrações do SAP. Este projeto simula esse cenário e mostra como organizar os dados no **Databricks** e entregá-los prontos para análise no **Power BI**, cobrindo:

- **Custo de frete e volumetria** de entrada (fornecedores → CD) e saída (CD → clientes) por estado;
- **Fluxo de pagamento** às transportadoras, da solicitação do frete até o pagamento;
- **Divergência de cobrança**, quando o valor faturado pela transportadora fica acima do previsto.

#### Tecnologias usadas e suas aplicações

- **Databricks (SQL) →** Armazenamento e tratamento dos dados em camadas (arquitetura medalhão).
- **Power BI →** Dashboards conectados diretamente às tabelas finais (gold) do Databricks.

# Arquitetura da solução

<script type="module">
    import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
    mermaid.initialize({ startOnLoad: true });
  </script>
<pre class="mermaid">


flowchart LR
    A["SAP (simulado)<br/>CSV"] --> B["Bronze<br/>dado bruto"]
    B --> C["Silver<br/>limpo e padronizado"]
    C --> D["Gold<br/>pronto para análise"]
    D --> E["Power BI"]
</pre>

A base simulada tem cerca de **8 mil fretes** (jan–nov/2026), 6 transportadoras e os 27 estados brasileiros, além do histórico de cada etapa do fluxo de pagamento.

<!-- PRINT 1: catálogo do Databricks mostrando o schema "fretes" com as tabelas bronze, silver e gold -->
<img
  src="/images/BI/Fretes/databricks_catalogo.png"
  alt="Tabelas no Databricks"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

## Bronze

Dado bruto, do jeito que viria da extração do SAP, com os problemas comuns desse tipo de arquivo: datas no formato `dd.MM.yyyy`, números com vírgula decimal, siglas de UF com espaços e letras minúsculas e linhas duplicadas.

## Silver

Camada de limpeza e padronização. Uma linha por frete, com tipos corretos, sem duplicidades e já enriquecida com o nome da transportadora, o estado e a região.

```sql
CREATE OR REPLACE TABLE silver_fretes AS
SELECT DISTINCT
  CAST(ID_FRETE AS BIGINT)                                   AS id_frete,
  TO_DATE(DT_SOLICITACAO, 'dd.MM.yyyy')                      AS dt_solicitacao,
  UPPER(TRIM(UF_DESTINO))                                    AS uf_destino,
  TRY_CAST(REPLACE(VALOR_PREVISTO, ',', '.') AS DECIMAL(12,2)) AS valor_previsto
  -- ...demais colunas
FROM bronze_fretes;
```

## Gold

Tabelas prontas para o Power BI:

- **gold_custo_volumetria_mensal:** custo, peso e quantidade de fretes por mês, tipo de movimento, estado e transportadora.
- **gold_fluxo_pagamento:** uma linha por frete com a data de cada etapa (solicitado → coletado → entregue → faturado → aprovado → pago), o tempo entre as etapas, o status atual e a divergência entre o valor previsto e o faturado.

Na gold ficam apenas **somas**. Razões como custo por kg e percentual de divergência são calculadas em DAX, para que o resultado fique correto com qualquer filtro aplicado no relatório.

# Power BI

## Custo do frete e Volumetria

Visão do custo e do volume movimentado, com filtros por tipo de movimento, região e mês.

<!-- PRINT 2: página 1 do Power BI -->
<img
  src="/images/BI/Fretes/pagina_custo_volumetria.jpg"
  alt="Custo do frete e volumetria"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

1. **Custo previsto por mês:** evolução mensal da entrada e da saída, com os picos de sazonalidade (Dia das Mães e Natal).
2. **Custo por kg por estado:** Norte e Nordeste concentram os maiores custos por kg, pela distância do CD.
3. **Custo previsto por transportadora:** participação de cada transportadora no custo total.

## Fluxo de Pagamento

Acompanhamento do pagamento às transportadoras, do pedido de frete ao pagamento.

<!-- PRINT 3: página 2 do Power BI -->
<img
  src="/images/BI/Fretes/pagina_fluxo_pagamento.jpg"
  alt="Fluxo de pagamento"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Cards

1. **Fretes em aberto:** fretes que ainda não chegaram à etapa de pagamento.
2. **Valor a pagar:** soma do valor faturado dos fretes já faturados ou aprovados.
3. **Divergência (%):** percentual de fretes cobrados mais de 2% acima do valor previsto.
4. **Lead time médio:** tempo médio, em dias, da solicitação até o pagamento.

### Gráficos

1. **Fretes por etapa:** em que ponto do fluxo os fretes estão parados.
2. **Divergência por transportadora:** quem mais cobra acima da tabela. Cobranças divergentes travam a conferência e atrasam o pagamento.
3. **Tempo médio de cada etapa por transportadora:** onde está o gargalo no ciclo de cada transportadora.