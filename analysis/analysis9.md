## Qual a receita mensal estimada de assinaturas ativas?

```sql
WITH products_subscriptions AS(
SELECT product_name,
monthly_fee,
SUM(monthly_fee) AS total,
COUNT(monthly_fee) AS qty_fee,
FROM `fintech_project.subscriptions` AS s
LEFT JOIN `fintech_project.products` p
ON s.product_id = p.product_id
WHERE status = "Active"
GROUP BY product_name, monthly_fee
)

SELECT product_name, monthly_fee, total, qty_fee, SUM(total) OVER() AS general_total
FROM products_subscriptions
GROUP BY product_name, monthly_fee, total, qty_fee
```

![resultado](../images/result09.png)

A análise das assinaturas ativas revela que a receita recorrente da empresa está concentrada principalmente nos produtos de cartão de crédito premium. O Black Card é o principal responsável pelo faturamento, gerando 599,60, seguido pelo Insurance Premium (159,80) e pelo Gold Card (149,70). Juntos, esses produtos representam a maior parte da receita total de 939,00, demonstrando que os clientes estão mais dispostos a pagar por benefícios e serviços de maior valor agregado.

Por outro lado, produtos como Basic Card, Personal Loan 12x, Investment Account e Digital Savings possuem clientes ativos, mas não geram receita de assinatura, pois não possuem mensalidade. Embora possam contribuir para outros tipos de receita, eles atualmente não participam do faturamento recorrente observado.

Como possíveis ações, a empresa pode investir em estratégias de upgrade para converter usuários de produtos gratuitos para planos premium, aumentando a receita sem necessariamente ampliar a base de clientes. Também vale analisar por que produtos como Investment Account e Digital Savings não possuem monetização recorrente, avaliando a criação de versões premium com benefícios exclusivos. Além disso, a forte dependência de poucos produtos para a geração de receita sugere a necessidade de diversificar as fontes de faturamento, reduzindo riscos caso a demanda pelos cartões premium diminua no futuro.