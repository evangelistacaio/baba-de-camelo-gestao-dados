# 📊 Sistema de Gestão Financeira & BI — Bloco Baba de Camelo

Arquitetura completa de ingestão, armazenamento relacional e visualização de dados desenvolvida para gerenciar o fluxo financeiro, custos operacionais e recebíveis do projeto musical **Bloco Baba de Camelo**.

🔗 **[Acessar Dashboard Interativo no Looker Studio](https://datastudio.google.com/s/hZl62vrsMtk)**

---

## 🎯 Contexto e Problema de Negócio

A operação financeira de um projeto musical envolve contratos com dinâmicas muito distintas: apresentações recorrentes em casas noturnas (pagamento à vista e equipe enxuta) convivem com eventos corporativos, casamentos e carnaval (contratos de maior porte, pagamentos parcelados com sinal + parcelas futuras e múltiplos centros de custo variáveis).

Gerenciar esse cenário em planilhas tradicionais gerava três gargalos principais:
1. **Previsibilidade de Caixa:** Parcelas espalhadas em colunas horizontais dificultavam a projeção real de entradas por mês.
2. **Apuração de Margem e Rateio:** Necessidade de consolidar custos variáveis por apresentação (banda, equipe técnica, impostos, comissões, som/luz e logística) para calcular o lucro líquido, a retenção administrativa da produtora e a cota de distribuição entre sócios.
3. **Atrito Operacional no Cadastro:** Lançar manualmente cada novo evento em múltiplas abas aumentava o tempo operacional e o risco de inconsistência entre o contrato fechado e o controle de vencimentos.

---

## ⚙️ Como o Sistema Funciona (Arquitetura Ponta a Ponta)

O sistema foi desenhado sob o conceito de **Fonte Única de Verdade (Single Source of Truth)**, integrando três camadas conectadas:

    [ 1. Input via Chat (IA) ] ──▶ [ 2. Banco Relacional (Sheets) ] ──▶ [ 3. BI Automático (Looker) ]
       Dados brutos do contrato        Normalização, IDs e Fórmulas         Atualização automática
       estruturados por IA             (ARRAYFORMULA / VLOOKUP / SUMIFS)    e filtros dinâmicos

### 1. Ingestão de Dados via Chat (Automação de Cadastro)
A entrada de dados não é feita preenchendo linhas diretamente na planilha. Sempre que um novo show é fechado, o cadastro acontece por meio de um fluxo conversacional assistido por Inteligência Artificial:
* **Extração de Entidades:** As informações da negociação (contratante, data, cidade/local, formato do evento, cachê bruto, condição de parcelamento, músicos escalados e custos de produção) são enviadas em linguagem natural no chat.
* **Gravação Multi-Tabela:** O fluxo estrutura os dados e alimenta automaticamente as abas do banco: gera o registro mestre do show com um identificador único (`ID do Show`), desdobra cada parcela na tabela de vencimentos (padronizando o sinal como Parcela 1) e cria o acompanhamento correspondente na tesouraria quando há movimentação financeira ou adiantamentos.

### 2. Armazenamento e Modelagem Relacional (Google Sheets)
O **Google Sheets** funciona como camada de banco de dados relacional, separado em três tabelas interligadas pela chave primária **`ID do Show`**:

* **`Todos os Shows` (Tabela Fato Mestre — Granularidade: 1 linha por evento):**
  * Centraliza o cadastro completo de cada apresentação (51 atributos estruturados), incluindo dados comerciais, localização, categoria do evento, cachê bruto e todos os centros de custo discriminados (direção de bateria, baterista, percussionistas, músicos extras, roadies, produção, audiovisual, impostos NF/ECAD, comissões, sonorização, estrutura, transporte, alimentação e hospedagem).
  * **Regras de Negócio Automatizadas:** Calcula dinamicamente o `Custo Total`, o `Lucro Líquido`, a `Retenção Administrativa (10%)` (condicional ao tipo de evento), o `Lucro a Distribuir` e a `Cota por Sócio (33,33%)`.
* **`Vencimentos` (Tabela Transacional de Parcelas — Granularidade: 1 linha por parcela):**
  * Normaliza o fluxo de recebíveis linha a linha (`ID do Show`, `Nº da Parcela`, `Data de Vencimento`, `Valor da Parcela` e `Status`: `Recebido` ou `A receber`).
  * **Integridade Referencial:** Utiliza `ARRAYFORMULA` + `VLOOKUP` para herdar automaticamente o nome e a data do evento a partir do `ID do Show`, evitando redundância de digitação. Em sentido inverso, alimenta as colunas `Total Recebido` e `Total a Receber` da tabela mestre por meio de `SUMIFS`.
* **`Tesouraria` (Controle de Caixa, Rendimentos e Adiantamentos):**
  * Consolida a posição financeira de contratos específicos e parcelados, cruzando `Cachê Bruto`, `Total Recebido`, `Total a Receber`, `Rendimento CDI Acumulado`, `Adiantamentos por Sócio`, `Pagamentos Adiantados` de fornecedores, `Saldo Atual CDI` e `Status do Acerto` (`Quitado` ou `Em Aberto`).

### 3. Atualização Automática do Dashboard (Looker Studio)
O **Looker Studio** está conectado diretamente às três abas do Google Sheets:
* Sempre que um novo show é registrado via chat ou uma parcela tem seu status alterado de `A receber` para `Recebido`, as fórmulas matriciais recalculam os saldos na planilha e o painel reflete o novo cenário automaticamente, sem necessidade de reconfigurar gráficos ou importar arquivos manualmente.
* Os controles de filtro foram configurados para facilitar a análise executiva e operacional — incluindo regras na aba de **Vencimentos** para destacar apenas eventos e parcelas com saldo pendente (`A receber`).

---

## 📈 Estrutura Analítica do Dashboard (6 Páginas)

### 1. Gerais (Visão Executiva)
Consolidado de **Cachê Bruto**, **Custo Total**, **Comissão**, **Lucro Líquido**, **Retenção Empresa** e **Lucro Sócio**, com filtros dinâmicos por evento e data.
![Visão Geral](assets/01-gerais.jpeg)

### 2. Banda (Custos Musicais)
Acompanhamento individualizado dos cachês de direção de bateria, bateristas e percussionistas escalados em cada apresentação.
![Banda](assets/02-banda.jpeg)

### 3. Equipe (Produção e Técnica)
Detalhamento dos investimentos com roadies, produção executiva, captação audiovisual e participações especiais.
![Equipe](assets/03-equipe.jpeg)

### 4. Logística e Impostos
Controle de tributação (NF/ECAD), comissões comerciais, transporte, estrutura de palco e sonorização/iluminação.
![Logística e Impostos](assets/04-logistica-impostos.jpeg)

### 5. Tesouraria
Visão consolidada por contrato cruzando valores recebidos, saldo a receber, rendimento acumulado em CDI e adiantamentos realizados.
![Tesouraria](assets/05-tesouraria.jpeg)

### 6. Vencimentos (Fluxo de Recebíveis)
Cronograma ordenado pela data de vencimento das parcelas futuras para acompanhamento diário de cobrança e previsibilidade de caixa.
![Vencimentos](assets/06-vencimentos.jpeg)

---

## 🛠️ Stack Tecnológica

* **Automação de Input:** Fluxo conversacional com IA + Integração Google Workspace (Sheets API)
* **Banco de Dados & ETL:** Google Sheets (modelagem relacional, `ARRAYFORMULA`, `VLOOKUP`, `SUMIFS` e regras condicionais)
* **Business Intelligence:** Looker Studio (campos calculados, formatação condicional e filtros dinâmicos em nível de página e controle)

---

## 🔒 Governança e Privacidade (LGPD)

Para fins de demonstração pública neste portfólio, **todos os dados financeiros, valores de cachês, rendimentos, nomes de contratantes, locais, fornecedores e notas fiscais exibidos na base conectada ao painel são fictícios**, tendo sido anonimizados e escalados artificialmente apenas para demonstração técnica da arquitetura de BI.
