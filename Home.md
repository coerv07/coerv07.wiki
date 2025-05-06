Welcome to the coerv07 wiki!
# Documentação de Queries SQL do Projeto

Este **Issue** centraliza todas as consultas SQL utilizadas no projeto. Cada consulta será documentada aqui, e o código correspondente será vinculado para facilitar o entendimento.

## 1. Consulta SQL: Promoções Ativas por Data

### Descrição da Query
Esta consulta filtra as promoções ativas com base nas datas de início e fim fornecidas.

### Código SQL
```sql
SELECT PR.codprecoprom,
       PR.DESCRICAO AS DESCPROMO,
       PR.CODPROD,
       (SELECT DESCRICAO
          FROM PCPRODUT
         WHERE CODPROD = PR.CODPROD) AS DESCPROD,
       PR.PRECOFIXO,
       PR.DTINICIOVIGENCIA,
       PR.DTFIMVIGENCIA,
       PR.ENVIAFV,
       PR.ACEITADESCPRECOFIXO,
       PR.ACEITAACRESCIMOPRECOFIXO
  FROM PCPRECOPROM PR
 WHERE PR.dtiniciovigencia BETWEEN TO_DATE(:DTINI, 'DD-MM-YYYY') AND TO_DATE(:DTFIM, 'DD-MM-YYYY')
   AND PR.DTFIMVIGENCIA BETWEEN TO_DATE(:DTINI, 'DD-MM-YYYY') AND TO_DATE(:DTFIM, 'DD-MM-YYYY')
   AND PR.DTFIMVIGENCIA >= TRUNC(SYSDATE)
 ORDER BY PR.CODPRECOPROM DESC
