## Clientes com desconto aplicado gastam mais ou menos em média do que sem desconto?

```sql
WITH customer_spend AS (
    SELECT
        customer_id,
        CASE
            WHEN MAX(discount) > 0 THEN 'Com desconto'
            ELSE 'Sem desconto'
        END AS grupo_desconto,
        AVG(amount) AS gasto_medio_cliente
    FROM `fintech_project.transactions`
    GROUP BY customer_id
)

SELECT
    grupo_desconto,
    ROUND(AVG(gasto_medio_cliente), 2) AS gasto_medio
FROM customer_spend
GROUP BY grupo_desconto
```

![resultado](../images/result10.png)

Os resultados indicam que clientes que receberam algum desconto apresentam um gasto médio de 4.314,49, enquanto clientes que nunca receberam desconto possuem um gasto médio de apenas 415,00. Essa diferença sugere uma forte associação entre descontos e maior volume de gastos. Uma possível interpretação é que os descontos estão sendo direcionados aos clientes mais valiosos ou que a concessão de descontos incentiva um aumento significativo no consumo. No entanto, apenas essa métrica não permite concluir causalidade, sendo necessário investigar o perfil e a frequência de compra desses clientes.

## Quantos clientes existem em cada grupo e qual é o gasto total gerado por eles?

```sql
WITH customer_spend AS (
    SELECT
        customer_id,
        CASE
            WHEN MAX(discount) > 0 THEN 'Com desconto'
            ELSE 'Sem desconto'
        END AS grupo_desconto,
        SUM(amount) AS gasto_total_cliente
    FROM `fintech_project.transactions`
    GROUP BY customer_id
)

SELECT
    grupo_desconto,
    COUNT(*) AS qtd_clientes,
    ROUND(AVG(gasto_total_cliente), 2) AS gasto_medio_cliente,
    ROUND(SUM(gasto_total_cliente), 2) AS gasto_total_grupo
FROM customer_spend
GROUP BY grupo_desconto]
```

![resultado](../images/result10_1.png)

Os clientes que receberam desconto representam apenas 5 dos 15 clientes da base (33%), mas são responsáveis por 81.520,50 do volume movimentado, enquanto os 10 clientes sem desconto somam apenas 13.369,90. Além disso, o gasto médio por cliente no grupo com desconto é de 16.304,10, contra 1.336,99 no grupo sem desconto, uma diferença de mais de 12 vezes.

Esses resultados sugerem que os descontos não estão sendo distribuídos de forma aleatória. É provável que a empresa esteja concedendo descontos para clientes de maior valor ou que os clientes que recebem descontos apresentem um nível de engajamento e consumo significativamente superior. Do ponto de vista de negócio, a estratégia parece estar alinhada com a retenção e incentivo dos clientes mais rentáveis.