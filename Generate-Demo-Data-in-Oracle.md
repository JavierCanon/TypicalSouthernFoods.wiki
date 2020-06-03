```
INSERT INTO TSFOODS.invoices(ID_CLIENT, ID_TABLE, ID_WAITER, INVOICE_DATE)
SELECT
  floor(dbms_random.value(544, 1000))
, floor(dbms_random.value(1, 8))
, floor(dbms_random.value(1, 5))
, TO_DATE( TRUNC( DBMS_RANDOM.VALUE (5372000, 5373484)), 'J')
FROM TSFOODS.invoices
;
```

```
DEFINE menuitem = floor(dbms_random.value(1, 8));

INSERT INTO TSFOODS.invoices_det(ID_INVOICE, RECIPE_NAME, PRICE)
SELECT
     invoices.ID
    ,(SELECT NAME FROM TSFOODS.recipes WHERE recipes.ID = &menuitem) RECIPE_NAME
    ,(SELECT PRICE FROM TSFOODS.recipes WHERE recipes.ID = &menuitem) PRICE
FROM TSFOODS.invoices
ORDER BY
	invoices.ID ASC 
-- FETCH NEXT 1000 ROWS ONLY
;
```


