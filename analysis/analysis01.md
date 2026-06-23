# Quais clientes são do segmento Premium?

```sql
SELECT name, segment FROM `fintech_project.customers`
WHERE segment = 'Premium'
ORDER BY name
```

![resultado](../images/result01.png)

_Aproximadamente 46% dos clientes são do segmento Premium_

# Quanto dinheiro os clientes premium geram?

```sql
SELECT DISTINCT name, segment, SUM(amount) OVER() AS premium_total_amount
FROM `fintech_project.customers` AS c
LEFT JOIN `fintech_project.transactions` AS t
ON c.customer_id = t.customer_id
WHERE segment = 'Premium'
GROUP BY name, segment, amount


```

![resultado](../images/result01_1.png)

_Os clientes Premium contribuiram com R$ 86.920,50 no faturamento. Isso representa 91% de todo o dinheiro que entrou para a empresa_

```sql
SELECT DISTINCT name, segment, SUM(amount) OVER() AS premium_total_amount
FROM `fintech_project.customers` AS c
LEFT JOIN `fintech_project.transactions` AS t
ON c.customer_id = t.customer_id
WHERE segment = 'Standard'
GROUP BY name, segment, amount


```

![resultado](../images/result01_2.png)

Apenas R$ 7.969,00 ou 9% do faturamento foi gerado pelos clientes do segmento Standard. Este representa 54% do segmento de todos os clientes

Entende-se portanto que menos da metade dos clientes geram a gigantesca maioria da receita da empresa, expondo que um caso caso de CHURN de cliente Premium pode ser extremamente impactante. Além de que o custo para manter e adquirir clientes Standard pode não compensar. Sendo recomendado a empresa focar o máximo possível em transformar os clientes básicos em Premium através de programas de fidelidade, benefícios exclusivos, entre outras estratégias.
