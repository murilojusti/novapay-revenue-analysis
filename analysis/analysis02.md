## Quais transações aprovadas passaram de R$1.000,00 da maior pra menor?

```sql
SELECT * FROM `fintech_project.transactions`
WHERE amount > 1000 AND status = 'Approved'
ORDER BY amount DESC
```

![resultado](../images/result02.png)

_30% das transações aprovadas foram maiores que o valor de R$1000,00. Sendo a mais alta no valor de R$12000,00_ 

## Quais foram os clientes responsáveis por essas transações?

```sql
WITH amount_by_customer AS(
  SELECT name, amount, category, status, segment
  FROM `fintech_project.transactions` AS t
  LEFT JOIN `fintech_project.customers` AS c
  ON t.customer_id = c.customer_id
  WHERE amount > 1000 AND status = 'Approved'
)

SELECT name, amount, SUM(amount) OVER(PARTITION BY name) as total_amount
FROM amount_by_customer
GROUP BY name, amount, segment
ORDER BY amount DESC
```

![resultado](../images/result02_1.png)

É perceptível que a maior parte do valor gasto está agrupado entre poucos clientes.

Outra observação é que o cliente que trouxe mais faturamento gastou quase o dobro do que a segunda melhor cliente.

Este cliente está localizado na Argentina, e apesar de ser o único da lista nesta região, é uma prova que o país tem potencial de trazer outros ótimos clientes como ele. Portanto é uma boa ideia tomar ações com foco na Argentina.