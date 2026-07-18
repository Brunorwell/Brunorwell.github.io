+++
categories = ["automacao"]
coders = []
date = 2026-05-13T23:00:00Z
description = "Automação criada para apoiar o Power BI - Budget de projetos"
image = "logos/power_automate.png"
title = "Power Automate"
type = "post"

[[tech]]
logo = "/logos/power_automate.png"
name = "Power Automate"

[[tech]]
logo = "/logos/pwb.svg" 
name = "Power BI"
+++

# Automação de lembrete de atualização de forecast

Esse fluxo faz parte da solução <a href="/portfolio/bi_budget/">Power BI - Budget de projetos</a>. Para garantir a consistência no ajuste mensal de forecasts, foi necessária a criação de uma automação no Power Automate que lembrasse e cobrasse os líderes de projetos pelo ajuste.

A regra de negócio estabelecida foi que, sempre no terceiro dia útil, um e-mail seria enviado, se itens de forecast ainda não tivessem passado por reajuste ao líder de projeto; no quarto e décimo dia útil, ele seria enviado ao gestor responsável em cópia.

## A seguir, segue um fluxograma do algoritmo

#### Extração de dados automatizada

O próprio modelo semântico do Power BI - Budget de projetos é utilizado para a verificação de dias úteis e projetos pendentes de atualização.

  <script type="module">
    import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
    mermaid.initialize({ startOnLoad: true });
  </script>
<pre class="mermaid">

flowchart TB

    classDef trigger fill:#e6f2ff,stroke:#0078d4,color:#000;
    classDef powerbi fill:#edf7ed,stroke:#107c10,color:#000;
    classDef control fill:#f4ecff,stroke:#7f56d9,color:#000;
    classDef dataop fill:#faf5ff,stroke:#8b5cf6,color:#000;
    classDef email fill:#eef6ff,stroke:#106ebe,color:#000;
    classDef endnode fill:#f5f5f5,stroke:#888,color:#000;

    A["Recurrence - <br/>Every Day 08:30"]:::trigger

    B["Run a query against a dataset - <br/>Extracting applicable date info"]:::powerbi

    C{"Condition -<br/>applicable day?"}:::control

    D["Run a query against a dataset - <br/>Extracting forecast pending items"]:::powerbi

    Z1["End"]:::endnode

    A --> B
    B --> C

    C -- True --> D
    C -- False --> Z1

</pre>

O fluxo roda sempre às 08:30 AM garantindo que o usuário possa se programar para realizar a atividade. A ação **Run a query against a dataset** é usada para extrair dados do modelo semântico.

A seguinte query DAX extrai da tabela _calendar_ um JSON que contém um array que pode ser composto por apenas quatro possibilidades:

- A data do terceiro dia útil do mês
- A data do quarto dia útil do mês
- A data do décimo dia útil do mês
- Um array vazio

![](/images/Power_Automate/dax_calendar.png)

Devido ao filtro:
```DAX
'Calendar'[Dia Útil do Mês Ranking] IN {3, 4, 10}
```
##### Output da query

Supondo, que a automação rode ao quarto dia útil, esse serie o output da query:

| [Data] | [Ranking] |
|---|---|
| 06/07/2026 | 4 |

O output sempre será um array com apenas uma linha, ou vazio, se a data retornada por TODAY() não for um dia útil aplicável.

Após a extração dos dados, é aplicado um teste condicional: se o ranking do dia for 3, 4 ou 10, o fluxo segue para a etapa **"Run a query against a dataset - Extracting forecast pending items"**; se não for um dia útil aplicável, o fluxo para.

#### Extraindo dados de status de itens pendentes

<pre class="mermaid">
flowchart TB

    classDef trigger fill:#e6f2ff,stroke:#0078d4,color:#000;
    classDef powerbi fill:#edf7ed,stroke:#107c10,color:#000;
    classDef control fill:#f4ecff,stroke:#7f56d9,color:#000;
    classDef dataop fill:#faf5ff,stroke:#8b5cf6,color:#000;
    classDef email fill:#eef6ff,stroke:#106ebe,color:#000;
    classDef endnode fill:#f5f5f5,stroke:#888,color:#000;

    A["Run a query against a dataset - <br/>Extracting forecast pending items"]:::powerbi

    B{"Condition - <br/> "Empty array?""}:::control

    C["For each CPM do"]:::dataop

    Z1["End"]:::endnode

    A --> B

    B -- False --> C
    B -- True --> Z1
</pre>

Caso você não tenha lido o tópico da página de status update do Power BI - Budget, existem três tipos de status de atualização do forecast:

- 🟢 **Forecast up to date** → Valores atualizados para o mês vigente
- 🔴 **Forecast must be updated** → Valores que ainda não foram atualizados
- ⚠️ **No value assigned** → Nenhum valor ainda inserido

A seguinte query DAX retorna um JSON com apenas itens de status 🔴 e ⚠️:

![](/images/Power_Automate/dax_itens_shold_update.svg)

Se não houver nenhum item para ser atualizado, o _array_ do JSON estará vazio e o fluxo irá parar; caso contrário, ele seguirá para o passo **For each CPM do**

#### Envio automátizado de e-mail

O algoritmo segue para o envio personalizado para cada gerente de projeto. Cada gerente de projeto recebe um e-mail contendo uma tabela com itens que precisam ser atualizados.

Se for o terceiro dia útil, o e-mail é enviado apenas para o gerente de projeto. Se não houver atualização dos dados, no quarto e décimo dia útil, o gerente responsável é incluído em cópia.

<pre class="mermaid">
flowchart TB

    classDef trigger fill:#e6f2ff,stroke:#0078d4,color:#000;
    classDef powerbi fill:#edf7ed,stroke:#107c10,color:#000;
    classDef control fill:#f4ecff,stroke:#7f56d9,color:#000;
    classDef dataop fill:#faf5ff,stroke:#8b5cf6,color:#000;
    classDef email fill:#eef6ff,stroke:#106ebe,color:#000;
    classDef endnode fill:#f5f5f5,stroke:#888,color:#000;

    H["For each CPM do"]:::control

    I["Filter JSON array by CPM"]:::dataop

    J["Create HTML Table with itens"]:::dataop

    K{"Condition - Follow-up?"}:::control

    L["Send Email to Project Manager and direct manager"]:::email

    M["Send Email only to Project Manager"]:::email

    H --> I
    I --> J
    J --> K

    K -- True --> M
    K -- False --> L
</pre>

