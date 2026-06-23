## Quais produtos têm mensalidade acima de R$ 0?

```sql
SELECT * FROM `fintech_project.products`
WHERE monthly_fee > 0
```

![resultado](../images/result03.png)

_Dos 9 produtos, 4 cobram mensalidade, sendo cartões de 
crédito ou seguros._

## Quais desses produtos são usados por quais clientes?

```sql
SELECT name, product_name, monthly_fee
FROM `fintech_project.subscriptions` AS s
LEFT JOIN `fintech_project.customers` AS c
ON s.customer_id = c.customer_id


LEFT JOIN `fintech_project.products` AS p
ON s.product_id = p.product_id

WHERE monthly_fee > 0
ORDER BY product_name
```

![resultado](../images/result03_1.png)

 O cartão "Gold Card", é o plano mais barato, e o que mais tem clientes pagantes. Porém o "Black Card" traz quase o triplo de faturamento mesmo com menos clientes.