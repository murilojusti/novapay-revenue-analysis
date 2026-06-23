## Qual o volume total e médio de transações por categoria de gasto?

```sql
SELECT 
    category, 
    SUM(amount) AS total_amount, 
    AVG(amount) AS average_amount, 
    COUNT(category) AS category_count,
    ROUND(
        SUM(amount) * 100.0 / SUM(SUM(amount)) OVER (),
        2
    ) AS percentage_of_sales
FROM `fintech_project.transactions`
GROUP BY category
ORDER BY category_count DESC
```

![resultado](../images/result04.png)

 A categoria "Eletronics" tem tanto a maior média quanto a maior soma do valor gasto em seus produtos e representa 47% do faturamento, porém é apenas a terceira de seis categorias em ordem de vendas. É importante que a empresa foque seus recursos nessa categoria.

A categoria "Food" é a segunda com mais vendas, porém com menos de R$1400,00 vendidos no total, uma média de apenas R$113,00 por venda e responsável por menos de 2% do faturamento. O ideal é aumentar a margem de lucro dos produtos nessa categoria, através da redução do seu custo ou do aumento de preço
