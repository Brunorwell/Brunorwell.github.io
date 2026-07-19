+++
categories = ["analise-de-dados"]
coders = []
date = 2026-07-13T23:00:00Z
description = "Solução de business intelligence desenvolvida no meu estágio para acompanhamento e análise de dados de budget de projetos, em suporte à equipe CPM (Customer Project Manager) da SEG Automotive."
#github = ["https://github.com/Brunorwell/Production_Order"]
image = "logos/pwb.svg"
title = "Power BI - Budget de Projetos"
type = "post"
[[tech]]
logo = "/logos/pwb.svg" 
name = "Power BI"
[[tech]]
logo = "/logos/power_apps.png"
name = "Power Apps"
[[tech]]
logo = "/logos/power_automate.png"
name = "Power Automate"

#[[tech]]
#logo = "/logos/python.svg"

[[tech]]
logo = "/logos/vba3.svg"
+++

> **Nota:** Os prints de tela e GIFs apresentados nesta **documentação utilizam dados fictícios**. As nomenclaturas internas da SEG Automotive também foram alteradas para preservar informações confidenciais.

# Breve contexto

O projeto Power BI - Budget de Projetos foi desenvolvido para apoiar os gerentes de projeto da SEG Automotive Brasil na análise e no acompanhamento do budget dos projetos. Um processo que antes era descentralizado em planilhas Excel e transações no SAP passou a ser centralizado, com o propósito de atender às necessidades específicas do time.

#### Tecnologias usadas e suas aplicações

- **SAP Script (VBA) →** Os dados de budget utilizados no BI têm origem no ERP SAP. Para a extração dos dados é utilizado um script SAP com VBA para orquestrar a automação.

- **Power BI →** Utilizado para dashboards, disponibilizando dados para atendimento das necessidades de negócio.

- **Aplicativo Power Apps →** O desenvolvimento de um aplicativo teve como objetivo garantir entradas de informação imunes a erros humanos (formato incorreto de números, nomenclaturas diferentes etc.) em dois casos específicos:
  - **Forecast →** Entrada de valores de forecast mensal e anual pelo líder do projeto.
  - **Budget aprovado →** Controle mais flexível do budget aprovado em comitê, para que as análises reflitam corretamente as alterações ocorridas ao longo da vida dos projetos.

- **Power Automate →** Foram criados fluxos no Power Automate para reduzir trabalho manual em operações como envio de e-mails automatizados e carregamento de dados.

# Arquitetura da solução

![](/images/BI/PWB/bi_diagrama.svg)

O fluxo começa na extração de dados do ERP SAP; eles são armazenados em uma pasta no SharePoint para que o Power BI possa ter atualizações automáticas agendadas.

Um fluxo no Power Automate extrai dados do realizado para uma tabela Excel que o aplicativo Power Apps disponibiliza quando o CPM vai modelar o forecast mensal e anual do projeto. O líder de projeto adiciona o forecast e o PMO adiciona o budget aprovado em comitê, e os dados são carregados no Power BI para análises.

# Power BI

## Forecast status update

Aba pensada para mostrar CCs (Cost Centers) que precisam de atualização de forecast, para apoio aos gerentes de projeto, e para que o gestor responsável possa acompanhar a consistência na utilização da ferramenta.

Existem três status de atualização:
- 🟢 **Forecast up to date** → Valores atualizados para o mês vigente
- 🔴 **Forecast must be updated** → Valores que ainda não foram atualizados
- ⚠️ **No value assigned** → Nenhum valor inserido

Por padrão, a página exibe uma tabela onde é possível ver os CCs e seus status de atualização. Na mesma página, o CPM pode interagir com o aplicativo para inserir dados de forecast clicando no botão do app.

### Página com o botão _Table_ selecionado

<style>
  .content img.sql-image-fullsize01 {
    max-width: 100% !important;
    width: auto !important;
    height: auto !important;
    display: block;
    margin: 0 auto;
  }
</style>

<img
  src="/images/BI/PWB/Budget de projetos_primeira_pagina.jpeg"
  alt="Primeira página"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Acessando o _App_ 

<img
  src="/images/BI/PWB/acessando app pelo BI.gif"
  alt="Acesso ao app"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

Para auxiliar o time na atualização de informações, desenvolvi um fluxo no Power Automate que, ao identificar os status 🔴 e ⚠️, dispara um e-mail sempre no terceiro dia útil para o líder de projeto responsável, com uma lista de itens que precisam de atualização, e nos quarto e décimo dias úteis faz uma escalação incluindo o gestor responsável em cópia. Caso queira conhecer o processo dessa automação, clique aqui: <a href="/portfolio/power_automate/">Power Automate</a>

## Budget & Forecast Overview by Month

Esta página foi desenvolvida para uma visão mensal dos projetos, cobrindo as seguintes demandas do gestor:

1. Comparativo do realizado vs. planejado e o BP (Business Plan)

2. Como o forecast mensal se comporta em relação ao BP e ao que foi planejado.

<img
  src="/images/BI/PWB/Budget de projetos_segunda_página-positivo.jpeg"
  alt="Segunda página"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Cards

1. **Full BP:** Representação do BP considerando todos os projetos.

2. **Remaining budget:** Representação do delta entre o realizado e o budget aprovado.

3. **BP - Forecast:** Representação do delta entre o BP e o forecast. Em teoria, no melhor cenário, o forecast não deveria ultrapassar o BP; o card fica vermelho se isso acontecer.

<img
  src="/images/BI/PWB/Budget de projetos_segunda_página-negativo.jpeg"
  alt="Segunda página negativa"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Gráficos

1. **Year to date cost:** Representação da evolução do realizado acumulando mês a mês (azul); a linha laranja representa o budget aprovado; a linha cinza representa o forecast acumulado mês a mês; e a barra verde representa o BP.

2. **Spending Change by Month:** Evolução do realizado mês a mês, mostrando a participação de cada mês no total gasto.

3. **Planned budget at Comite by CC line:** Comparativo entre o realizado acumulado e o planejado, detalhado por linha CC (diferentes alocações de budget dentro de um Cost Center).

4. **Proportion of Spending by CC line:** Proporção do realizado nas diferentes linhas CC mês a mês.

## Budget & Forecast Overview by Year

Esta página foi desenvolvida para uma visão anual dos projetos.

<img
  src="/images/BI/PWB/Budget de projetos_terceira_pagina-positivo.jpeg"
  alt="Terceira página positiva"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>



<img
  src="/images/BI/PWB/Budget de projetos_terceira_pagina-negativo.jpeg"
  alt="Terceira página negativa"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Cards

1. **Total real:** Soma total gasto ao longo dos anos do projeto.

2. **Annual forecast - Total planned:** Delta entre a soma do previsto anualmente e o planejamento aprovado. Idealmente, o resultado deve ser 0 ou menor que o planejado; foi adicionada uma formatação condicional para indicar essa propriedade.

3. **Total planned:** Soma do total planejado ao longo dos anos do projeto.

#### Gráficos

1. **Spending, Budget, and Forecast by Period:** Representação anual dos valores realizado, planejado e forecast para cada período.

2. **Spending and forecast Vs. Budget:** Representação do realizado e do forecast com detalhe (verde ou vermelho), mostrando em porcentagem o quanto ficaram abaixo ou acima do budget aprovado.

3. **Spending budget, and Forecast by accumulated period:** Representação acumulada das três categorias: Realizado, Planejado e Forecast.

# Power Apps

## Home

Como descrito anteriormente, o aplicativo possui o módulo de cadastro de budget e forecast. A página inicial direciona o usuário para cada funcionalidade do app.

<img
  src="/images/Power_apps/home.png"
  alt="Home do app"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

## Módulo Budget

### Modo híbrido: Visualização e histórico
Ao selecionar o CC e o ano, o usuário pode ver os dados previamente cadastrados, editar, excluir e adicionar novos itens, se necessário.

<img 
  src="/images/Power_apps/entra_budget.gif"
  alt="Entrando no módulo budget"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Operações CRUD

#### Cadastro e consulta

Para adicionar uma nova linha, basta clicar no botão **Add a line**. O a usuário ainda pode consultar qualquer budget cadastrado pela página de consulta (botão de lupa no canto superior direito).

<img
  src="/images/Power_apps/Salva_buget.gif"
  alt="Salvando budget"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

#### Exclusão e edição
Para excluir, basta clicar no ícone de lixeira; para editar, interagir diretamente nos itens previamente cadastrados.

<img
  src="/images/Power_apps/edita_remove_budget.gif"
  alt="Editar ou remover budget"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

## Forecast

### Modelagem 
O forecast mensal do ano vigente é definido uma vez por ano, mas passa por reajustes mensais com base nos valores reais. Assim, o ponto de partida é sempre o YTD (year-to-date) do projeto até o mês anterior, acumulado com as projeções mensais já realizadas. O objetivo principal é esclarecer ao gerente de projeto se seu projeto está dentro do previsto (budget aprovado pelo comitê e pelo BP).

O forecast anual de anos futuros é mais flexível, já que não há valores reais disponíveis, servindo como referência inicial para o budget que será aprovado nos anos seguintes.

### Demonstrativo geral de funcionalidades

<img
  src="/images/Power_apps/forecast_mensal_demonstrativo1.png"
  alt="Demonstrativo forecast mensal"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

#### Monthly Forecast

Nesse campo, o usuário pode definir os valores que acredita que serão debitados no centro de custo em determinado mês do ano atual. Como descrito anteriormente, a previsão utiliza o YTD até o mês anterior como ponto inicial e isso se reflete na interface do app: quando um mês fecha, o campo daquele mês é travado para edição (janeiro até junho aparecem em azul, indicando que o mês está fechado) e o valor realizado substitui o forecast, auxiliando o gerente de projeto.

##### Demonstrativo de forecast mensal baseado no YTD

Observe que o valor previsto para julho foi R$ 1.000,00 e a subtração do budget em relação ao forecast resultava em uma sobra de R$ 122,75 do budget planejado.

<img
  src="/images/Power_apps/forecast_mensal_jul_aberto2.png"
  alt="Forecast mensal aberto"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

Nesse cenário hipotético, o valor real do mês de julho é R$ 2.000,00 e o saldo da subtração do Budget menos o forecast é R$ -877,25. 

<img
  src="/images/Power_apps/forecast_mensal_jul_fechado3.png"
  alt="Forecast mensal fechado"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Project Resume

Além do uso do travamento de meses, existe a tabela **Project Resume** que ajuda o usuário a ter uma visão geral do projeto, reduzindo a necessidade de consultar outras fontes. Os campos da tabela são:

- **Approved Budget:** Mesmo valor informado no módulo de cadastro de budget pelo PMO.

- **Spending YTD:** Somatório do realizado até o mês anterior.

- **Remaining Budget:** Diferença entre o budget e o Spending YTD.

- **Budget - Forecast:** Diferença entre o budget e o forecast acumulado até dezembro.

![](/images/Power_apps/forecast_mensal_project_resume2.png)


#### BP

Na dinâmica de trabalho da equipe, ficou a cargo do gerente de projetos informar o valor do Business Plan de um determinado projeto. Por esse motivo, o input desse valor ficou dentro deste módulo.

#### Toggle: Annual Forecast

Por fim, o botão estilo toggle leva o usuário para o layout de preenchimento do forecast anual.

### Operações CRUD

### Inserção do BP

Nem todos os projetos estão cobertos no BP; por isso, a opção de cadastro só é habilitada ao pressionar o checkbox "Included in the BP?". Ao marcar o chechbox, o campo BP é disponibilizado.

<img
  src="/images/Power_apps/salva_bp.gif"
  alt="Salvar BP"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Inserção e consulta do forecast mensal

Por padrão, o forecast mensal é disponibilizado após a seleção do centro de custo no dropdown. Se o usuário já tiver cadastrado valores mensais de forecast e de BP, os valores aparecem automaticamente. Adicionalmente, é possível consultar os valores previamente cadastrados na página de consulta (acessível ao clicar na lupa no canto superior direito).

<img
  src="/images/Power_apps/salva_forecast_mensal.gif"
  alt="Salvar forecast mensal"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Exclusão e edição do forecast mensal

Similar ao módulo de budget, para excluir ou editar algum item basta interagir diretamente no campo. Não existe opção de "apagar a linha do mês", sendo possível apenas deixar a linha vazia.

<img
  src="/images/Power_apps/edita_exclui_forecast_mensal.gif"
  alt="Editar ou excluir forecast mensal"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Inserção e consulta do forecast anual

Ao pressionar o botão **annual forecast**, o usuário pode adicionar dados de forecast anual clicando no botão **Add a line**. Esse layout também funciona como uma consulta de valores anuais.

<img
  src="/images/Power_apps/salva_forecast_anual.gif"
  alt="Salvar forecast anual"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>

### Exclusão e edição do forecast anual

Para editar, basta interajir diretamente nos itens previamente cadastrados. Similar ao módulo de budget, existe a opção de excluir uma linha para deletar algum registro.

<img
  src="/images/Power_apps/exclui_edita_forecast_anual.gif"
  alt="Excluir ou editar forecast anual"
  class="sql-image-fullsize01"
  style="max-width: 100% !important; width: auto !important; height: auto !important; display: block; margin: 0 auto;"
/>



