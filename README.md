# 📊 Dashboard de Vendas — Power BI

Projeto de estudo desenvolvido com **Power BI Desktop** para análise de dados de vendas de uma empresa fictícia do setor de eletrônicos. O objetivo é praticar as etapas completas de um projeto de BI: importação, tratamento, modelagem, criação de medidas DAX e construção de dashboard interativo.

---

## 🎯 Objetivo do Projeto

Construir um dashboard completo que responda às principais perguntas de negócio:

- Qual foi o faturamento total no período?
- Como as vendas evoluíram mês a mês?
- Quais produtos e categorias geram mais receita?
- Quais vendedores se destacam no ranking?
- Quais cidades têm melhor desempenho comercial?

---

## 🗂️ Estrutura do Repositório

```
dashboard-vendas-powerbi/
│
├── 📁 data/
│   └── base_dados_vendas_projeto.xlsx   # Base de dados original
│
├── 📁 dashboard/
│   └── dashboard_vendas.pbix            # Arquivo Power BI
│
├── 📁 images/
│   └── preview_dashboard.png            # Print do dashboard finalizado
│
└── README.md
```

---

## 📋 Sobre os Dados

| Campo | Descrição |
|---|---|
| `ID_Venda` | Identificador único de cada venda |
| `Data` | Data da venda (Jan–Jun 2024) |
| `Produto` | Nome do produto vendido |
| `Categoria` | Categoria do produto (Eletrônicos) |
| `Cliente` | Nome do cliente |
| `Cidade` | Cidade onde a venda ocorreu |
| `Quantidade` | Quantidade de itens vendidos |
| `Preco Unidade` | Preço unitário do produto (R$) |
| `Preco Total` | Valor total da venda (R$) |
| `Vendedor` | Nome do vendedor responsável |

**Volume:** 147 registros · **Período:** Janeiro a Junho de 2024  
**Produtos:** Notebook, Impressora, Headset, Monitor, Webcam, Teclado, Mouse, SSD  
**Vendedores:** Carlos, Pedro, Juliana, Mariana  
**Cidades:** Salvador, São Paulo, Belo Horizonte, Curitiba, Recife

---

## 🔧 Etapas do Projeto

### 1. Importação dos Dados
- Conexão com arquivo `.xlsx` via **Obter Dados → Excel**
- Seleção da aba `Vendas` no Navegador
- Abertura no Power Query para tratamento antes do carregamento

### 2. Tratamento no Power Query
- Verificação e ajuste dos tipos de dados (Data, Número, Texto)
- Criação da coluna **Nome do Mês** a partir da coluna Data
- Criação da coluna **Nº do Mês** para ordenação cronológica correta
- Formatação das colunas monetárias como moeda (R$)

### 3. Modelagem
- Ordenação da coluna `Nome do Mês` pela coluna `Nº do Mês`
- Verificação da estrutura na visão de Modelo
- Configuração de formatos de exibição nas colunas numéricas

### 4. Medidas DAX Criadas

```dax
Total Vendas = SUM(Vendas[Preco Total])

Qtd Total = SUM(Vendas[Quantidade])

Nº Pedidos = COUNTROWS(Vendas)

Ticket Médio = DIVIDE([Total Vendas], [Nº Pedidos])
```

### 5. Visuais do Dashboard

| Visual | Campos utilizados | Pergunta respondida |
|---|---|---|
| Cartões (KPI) | Total Vendas, Qtd Total, Nº Pedidos, Ticket Médio | Qual o resumo do período? |
| Gráfico de colunas | Mês × Total Vendas | Como as vendas evoluíram? |
| Gráfico de rosca | Produto × Total Vendas | Qual produto lidera? |
| Gráfico de barras | Vendedor × Total Vendas | Quem mais vendeu? |
| Gráfico de colunas | Cidade × Total Vendas | Qual praça se destaca? |
| Segmentações | Mês, Produto, Vendedor | Filtros dinâmicos |

---

## 💡 Aprendizados

- Tratamento de dados com **Power Query** (tipos, colunas calculadas, ordenação)
- Criação de medidas com **DAX** (SUM, COUNTROWS, DIVIDE)
- Construção de **relacionamentos** e modelagem de dados
- Boas práticas de **layout e design** de dashboards
- Uso de **cross-filter** nativo para interatividade entre visuais

---

## 🛠️ Tecnologias

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

---

## 📸 Preview

![Dashboard de Vendas 2024](images/dashboard_projeto.png)

---

## 🚀 Como Reproduzir

1. Faça o download ou clone este repositório
2. Abra o arquivo `dashboard/dashboard_vendas.pbix` no **Power BI Desktop**
3. Se necessário, atualize o caminho da fonte de dados em **Transformar Dados → Configurações da Fonte de Dados**
4. Clique em **Atualizar** para recarregar os dados

> **Requisito:** Power BI Desktop instalado (gratuito). [Download aqui](https://powerbi.microsoft.com/pt-br/desktop/)

---

## 👤 Autor
Aline Silva de Souza
https://www.linkedin.com/in/alinesdesouza/

Desenvolvido como projeto de estudo pessoal para praticar análise de dados com Power BI.

---

## 📄 Licença

Este projeto é de uso livre para fins educacionais.
