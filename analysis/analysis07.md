## Quais clientes Premium têm assinatura ativa de cartão de crédito?

```sql
WITH credit_cards_subscriptions AS(
SELECT product_name, category, status, customer_id, monthly_fee
FROM `fintech_project.subscriptions` AS s
LEFT JOIN `fintech_project.products` AS p
ON p.product_id = s.product_id
WHERE status = 'Active' AND category = "Credit Card"
)
SELECT name, product_name, category, status, segment, monthly_fee
FROM credit_cards_subscriptions
LEFT JOIN `fintech_project.customers` AS c
ON credit_cards_subscriptions.customer_id = c.customer_id
WHERE segment = "Premium"
```

![resultado](../images/result07.png)

Dos clientes Premium, todos seguem cartões de crédito com algum tipo de mensalidade. A maioria opta pelo Black Card. Juntos, os clientes deste segmento trazem mensalmente, aproximadamente R$700,00, indicando maior aceitação de serviços financeiros premium e potencial elevado de receita recorrente.

## Quais clientes Standard têm assinatura ativa de cartão de crédito?

```sql
WITH credit_cards_subscriptions AS(
SELECT product_name, category, status, customer_id, monthly_fee
FROM `fintech_project.subscriptions` AS s
LEFT JOIN `fintech_project.products` AS p
ON p.product_id = s.product_id
WHERE status = 'Active' AND category = "Credit Card"
)
SELECT name, product_name, category, status, segment, monthly_fee
FROM credit_cards_subscriptions
LEFT JOIN `fintech_project.customers` AS c
ON credit_cards_subscriptions.customer_id = c.customer_id
WHERE segment = "Standard"
```

![resultado](../images/result07_1.png)

Dos clientes Standard, a maioria prefere cartões de crédito sem mensalidade, o plano do Basic Card. Apenas um cliente Standard paga alguma mensalidade, a mais barata delas, mostrando a preferência desses clientes por produtos de entrada.