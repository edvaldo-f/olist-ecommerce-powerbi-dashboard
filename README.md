# Análise Comercial e Logística — E-Commerce Brasileiro (Olist)

Dashboard interativo desenvolvido em **Power BI** para analisar a evolução comercial, o desempenho regional e o impacto direto dos prazos de entrega na satisfação dos clientes (CSAT) do marketplace Olist entre setembro de 2016 e agosto de 2018.

---

## 1. Contexto e Perguntas de Negócio

O objetivo deste projeto é transformar dados transacionais de e-commerce em indicadores claros para apoiar decisões comerciais e logísticas, respondendo a três perguntas principais:

1. **Crescimento e Concentração de Receita:** Como o faturamento evoluiu ao longo do tempo e quais categorias de produtos concentram a maior parte da receita?
2. **Desempenho Regional:** Quais estados apresentam o maior Ticket Médio de compra?
3. **Impacto Logístico na Satisfação:** Quanto a satisfação do cliente (CSAT) cai quando o pedido é entregue após o prazo estimado?

---

## 2. Demonstração do Dashboard

[Arraste e solte aqui o arquivo .mp4 da gravação de navegação diretamente no editor do GitHub]

### Visão Geral (Faturamento de Produtos)
![Visão Geral do Dashboard](assets/dashboard.padrao.png)

### Exploração Interativa (Filtros Cruzados)
| Impacto Financeiro e Temporal dos Atrasos | Desempenho da Categoria Líder (Beleza & Saúde) |
| :---: | :---: |
| ![Filtro de Entregas Atrasadas](assets/dashboard.filtro1.png) | ![Filtro Categoria Beleza e Saúde](assets/dashboard.filtro2.png) |

---

## 3. Principais Insights e Respostas de Negócio

* **Evolução Temporal e Categorias Líderes:** A operação totalizou **96.477 pedidos entregues**, gerando **R$ 13,22 milhões** em receita de produtos (**R$ 15,42 milhões** considerando o frete) e um Ticket Médio geral de **R$ 137,04**. O faturamento apresentou trajetória consistente de crescimento entre setembro de 2016 e agosto de 2018, atingindo seu pico máximo em **novembro de 2017 com R$ 987.765,37** (impulsionado pela Black Friday). As categorias que mais concentraram receita foram **Beleza & Saúde (R$ 1,23 Mi)** e **Relógios & Presentes (R$ 1,17 Mi)**, que mantém curva ascendente contínua ao longo de todo o período.
* **Ticket Médio por Estado:** Os cinco estados com maior Ticket Médio concentram-se nas regiões Norte e Nordeste: **Paraíba (R$ 217,77)**, **Amapá (R$ 199,62)**, **Acre (R$ 199,14)**, **Alagoas (R$ 198,63)** e **Rondônia (R$ 187,99)** — com destaque para Paraíba e Alagoas liderando o indicador no Nordeste.
* **Queda Crítica de Satisfação nos Atrasos:** Enquanto o CSAT geral da operação é de **77,1%**, pedidos entregues **no prazo alcançam 82,7% de aprovação**, mas o índice despenca para **26,7% nos pedidos entregues com atraso** — uma queda de **56 pontos percentuais**. Ao filtrar apenas os pedidos atrasados, identifica-se que **R$ 985,92 mil** em vendas foram impactados por atrasos, com um gargalo logístico acentuado em **março de 2018**.

---

## 4. Arquitetura Técnica e Etapas do Projeto

### Fonte de Dados
* **Dataset:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
* **Tabelas modeladas:** `Pedidos`, `Itens`, `Pagamentos`, `Clientes`, `Produtos` e `Avaliacoes`, complementadas pelas tabelas analíticas `dCalendario` e `_Medidas` e pelo parâmetro de campo `Tipo de Faturamento`.

### Tratamento e Limpeza (ETL no Power Query)
* **Codificação e Localidade:** Importação em `UTF-8` e conversão de colunas monetárias com separador decimal americano (`.` para `,`) via tipagem por localidade (`en-US`).
* **Integridade das Chaves:** Remoção de registros duplicados nas chaves primárias (`order_id`, `product_id`, `customer_id`) e deduplicação de múltiplas avaliações por pedido em `Avaliacoes`.
* **Tratamento de Nulos e Higienização:** Preservação de datas nulas em pedidos não entregues para manter a integridade dos cálculos de prazo; substituição de categorias vazias por `"Sem Categoria"`; limpeza de espaços e quebras de linha em textos e padronização dos nomes de categorias e cidades.
* **Otimização:** Remoção de colunas descritivas fora do escopo analítico e tradução dos meios de pagamento, filtrando registros inconsistentes (`not_defined` com valor zerado).

### Modelagem Dimensional (Star Schema)
O modelo relacional separa tabelas **Dimensão** (`Clientes`, `Produtos`, `dCalendario`) e tabelas **Fato** (`Pedidos`, `Itens`, `Pagamentos`, `Avaliacoes`) conectadas por relacionamentos `1:*` de direção única, com chaves técnicas ocultadas na camada de visualização.

![Modelo Relacional Star Schema](assets/print.starschema.png)

### Principais Medidas DAX
Todas as fórmulas foram centralizadas na tabela `_Medidas`, utilizando um **Parâmetro de Campo** para alternar dinamicamente entre o faturamento líquido de produtos e o faturamento com frete incluso:

```dax
Pedidos Finalizados = 
CALCULATE(
    DISTINCTCOUNT(Pedidos[order_id]),
    Pedidos[status_pedido] = "delivered"
)

Faturamento = 
CALCULATE(
    SUM(Itens[preco]),
    Pedidos[status_pedido] = "delivered"
)

Faturamento com Frete = [Faturamento] + [Frete Total]

Ticket Medio = DIVIDE([Faturamento], [Pedidos Finalizados], 0)

CSAT = 
DIVIDE(
    CALCULATE(
        COUNTROWS(Avaliacoes),
        Avaliacoes[nota_avaliacao] >= 4
    ),
    [Total Avaliacoes],
    0
)
```

## 5. Como Executar Localmente
1. Faça o download do arquivo .pbix disponível na pasta dashboard/.
2. Abra o arquivo no Power BI Desktop (versão gratuita).
3. Utilize os filtros superiores para segmentar os dados por Ano, Estado e alternar entre Faturamento e Faturamento com Frete.

## Autor
Desenvolvido por [Edvaldo .F](https://github.com/edvaldo-f)

[LinkedIn](https://www.linkedin.com/in/edvaldo-neto-dados)
