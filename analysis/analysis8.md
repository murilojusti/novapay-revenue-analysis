## Para cada categoria de produto, qual o cliente com maior volume de gastos?

```sql
WITH customer_category_spend AS (
  SELECT
    p.category,
    c.customer_id,
    c.name,
    SUM(t.amount) AS total_spent
  FROM `fintech_project.transactions` t
  JOIN `fintech_project.products` p
    ON t.product_id = p.product_id
  JOIN `fintech_project.customers` c
    ON t.customer_id = c.customer_id
  GROUP BY
    p.category,
    c.customer_id,
    c.name
),

ranked_customers AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY category
      ORDER BY total_spent DESC
    ) AS rn
  FROM customer_category_spend
)

SELECT
  category,
  name,
  total_spent
FROM ranked_customers
WHERE rn = 1;
```

![resultado](../images/result08.png)

A análise dos resultados indica que a categoria Credit Card concentra o maior volume de gastos, com Felipe Rocha liderando os clientes dessa categoria ao acumular 41.400 em transações. Já na categoria Loan, o cliente com maior volume de gastos foi Bruno Lima, totalizando 5.000. A diferença expressiva entre os valores sugere que as operações relacionadas a cartões de crédito possuem uma participação muito mais relevante na movimentação financeira do que os empréstimos. Além disso, não foram registradas transações nas categorias Investment e Insurance, o que pode indicar baixa adesão a esses produtos ou ausência de movimentações no período analisado. 