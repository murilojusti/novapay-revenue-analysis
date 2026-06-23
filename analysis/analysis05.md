## Quais clientes gastaram mais de R$ 10.000 no total? 

```sql
SELECT
    c.name,
    SUM(t.amount) AS total_amount,
    c.country,
    c.segment,
    c.registration_date
FROM `fintech_project.customers` AS c
LEFT JOIN `fintech_project.transactions` AS t
    ON c.customer_id = t.customer_id
GROUP BY
    c.name,
    c.country,
    c.segment,
    c.registration_date
HAVING total_amount > 10000
ORDER BY total_amount DESC;
```
![resultado](../images/result05.png)

## Detalhando os clientes mais valiosos

```sql
SELECT
  c.name,
  c.country,
  c.segment,
  t.category,
  SUM(t.amount) AS gasto_categoria,
  SUM(SUM(t.amount)) OVER(PARTITION BY c.customer_id) AS total_gasto
FROM `fintech_project.customers` c
LEFT JOIN `fintech_project.transactions` t
  ON c.customer_id = t.customer_id
GROUP BY
  c.customer_id,
  c.name,
  c.country,
  c.segment,
  t.category
QUALIFY total_gasto > 10000
ORDER BY total_gasto DESC;
```

![resultado](../images/result05_1.png)

## Faturamento total

```sql
WITH amount_per_customer AS(
  SELECT name, SUM(amount) AS amount 
  FROM `fintech_project.customers` AS c
  LEFT JOIN `fintech_project.transactions` AS t
  ON c.customer_id = t.customer_id
  GROUP BY name
  ORDER BY amount DESC
)

SELECT SUM(amount) as total_amount
FROM amount_per_customer
```

![resultado](../images/result05_2.png)

Percebe-se que há 3 clientes com gastos superiores a R$10.000,00. Sabendo que a empresa faturou R$94.890,40 e os clientes mais lucrativos juntos gastaram R$75.000, entende-se que eles representam praticamente 80% do faturamento. Portanto, os 3 são peças fundamentais de análise.

Todos eles são do segmento Premium, além de serem registrados a pelo menos 3 anos

 Analisando as categorias que os clientes mais fizeram transações, algo claro é que "Travel" e "Eletronics" são as que mais trazem faturamento. Dos R$75.000,00 gastos pelos 3 clientes, R$39.700,00 foram em Eletronics, e R$31.100,00 em Travel.