# NovaPay Fintech — Customer & Revenue Analysis

![SQL](https://img.shields.io/badge/SQL-BigQuery-blue)
![Status](https://img.shields.io/badge/Status-Concluído-green)

## Contexto

A **NovaPay** é uma fintech latino-americana que oferece cartões de crédito, empréstimos, investimentos e seguros para clientes no Brasil, México e Argentina.

O time de dados recebeu um pedido da diretoria comercial: entender quem são os clientes mais valiosos, quais produtos geram mais receita e onde estão os principais riscos de churn.

Este projeto simula uma análise exploratória real usando **SQL puro no BigQuery** — o mesmo ambiente utilizado por equipes de dados em grandes empresas financeiras.

---

## Perguntas de negócio

| # | Pergunta | Análise |
|---|----------|---------|
| 01 | Qual o volume total de transações aprovadas por segmento de cliente? | [Ver análise](analysis/analysis01.md) |
| 02 | Quais clientes gastaram mais de R$ 1.000 no total? | [Ver análise](analysis/analysis02.md) |
| 03 | Quais produtos têm mensalidade paga? | [Ver análise](analysis/analysis03.md) |
| 04 | Qual o volume total e médio de transações por categoria de gasto? | [Ver análise](analysis/analysis04.md) |
| 05 | Quais clientes mais geram dinheiro? | [Ver análise](analysis/analysis05.md) |
| 06 | Quantas transações foram recusadas por cliente? | [Ver análise](analysis/analysis06.md) |
| 07 | Quais clientes Premium têm assinatura ativa de cartão de crédito? | [Ver análise](analysis/analysis07.md) |
| 08 | Qual cliente com maior volume de gastos por categoria? | [Ver análise](analysis/analysis8.md) |
| 09 | Qual a receita mensal estimada de assinaturas ativas? | [Ver análise](analysis/analysis9.md) |
| 10 | Clientes com desconto gastam mais do que clientes sem desconto? | [Ver análise](analysis/analysis10.md) |

---

## Estrutura do banco de dados

customers ──────────┐

├── subscriptions ── products

transactions ───────┘

| Tabela | Descrição |
|--------|-----------|
| `customers` | 15 clientes com segmento, país e data de cadastro |
| `products` | 9 produtos financeiros (cartão, empréstimo, investimento, seguro) |
| `transactions` | 50 transações com valor, categoria, status e desconto |
| `subscriptions` | Assinaturas ativas e canceladas por cliente |

---

## Conceitos de SQL aplicados

`SELECT` `WHERE` `GROUP BY` `HAVING` `ORDER BY` `JOIN` `LEFT JOIN` `Subqueries` `WITH (CTE)` `CASE WHEN` `Window Functions` `ROW_NUMBER()` `PARTITION BY` `AVG` `SUM` `COUNT`

---

## Principais insights

- **46% dos clientes geram 91% da receita** — a base Premium é altamente concentrada e deve ser prioridade de retenção
- **Clientes com desconto gastam em média 12x mais** — desconto pode ser alavanca de engajamento, mas exige análise de causalidade antes de escalar
- **Transações recusadas se concentram em clientes Standard** — possível indicador de limite de crédito inadequado para o perfil de gasto real

---

## Tecnologias

- **SQL** — BigQuery (Google Cloud)
- Dados sintéticos criados para fins educacionais