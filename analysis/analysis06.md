## Quantas transações foram recusadas por cliente?

```sql
SELECT name, COUNT(status) AS declined_transactions
FROM `fintech_project.transactions` AS t
LEFT JOIN `fintech_project.customers` AS c
ON t.customer_id = c.customer_id
WHERE status = 'Declined'
GROUP BY name
```

![resultado](../images/result06.png)

De um total de 50 transações, apenas 3 foram recusadas. Porém é interessante observar que duas delas foram feitas pela mesma cliente.

![resultado](../images/result06_1.png)

Analisando mais a fundo as transações recusadas é perceptível que nenhuma foi feita por um cliente Premium, mostrando ainda melhor que os clientes desse segmento são os mais valiosos. Além disso, a categoria "Food" teve dois registros de rejeição da transação, pela mesma cliente. Pelo lado positivo, juntando tudo, houve menos de R$200,00 recusados em transações, então esse tópico não é um grande problema