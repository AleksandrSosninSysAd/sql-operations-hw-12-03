# Домашнее задание «Операции с данными в SQL»
Автор: Соснин Александр

## Задание 1
```sql
SELECT DISTINCT district
FROM address
WHERE district LIKE 'K%a'
  AND district NOT LIKE '% %';
```
Результат: 7 районов (Kanagawa, Kalmykia, Kaduna, Karnataka, Kütahya, Kerala, Kitaa).

## Задание 2
```sql
SELECT payment_id, customer_id, amount, payment_date
FROM payment
WHERE payment_date >= '2005-06-15'
  AND payment_date <  '2005-06-19'
  AND amount > 10.00;
```
«По 18 июня включительно» = `< '2005-06-19'`, т.к. payment_date — DATETIME. В выборке присутствует дневной платёж 18.06 (id 12888) — граница учтена верно.
![Задания 1-2](1.png)

## Задание 3
```sql
SELECT rental_id, rental_date, inventory_id, customer_id
FROM rental
ORDER BY rental_date DESC
LIMIT 5;
```
Пять последних аренд (2006-02-14 15:16:03).

## Задание 4
```sql
SELECT REPLACE(LOWER(first_name), 'll', 'pp') AS first_name,
       LOWER(last_name) AS last_name
FROM customer
WHERE active = 1
  AND first_name IN ('Kelly', 'Willie');
```
LOWER применяется до REPLACE, т.к. имена в sakila хранятся в верхнем регистре: результат keppy / wippie.
![Задания 3-4](2.png)

## Задание 5*
```sql
SELECT email,
       SUBSTRING_INDEX(email, '@', 1)  AS local_part,
       SUBSTRING_INDEX(email, '@', -1) AS domain_part
FROM customer;
```
![Задание 5](3.png)

## Задание 6*
```sql
WITH parts AS (
  SELECT email,
         SUBSTRING_INDEX(email, '@', 1)  AS l,
         SUBSTRING_INDEX(email, '@', -1) AS d
  FROM customer
)
SELECT email,
       CONCAT(UPPER(LEFT(l, 1)), LOWER(SUBSTRING(l, 2))) AS local_part,
       CONCAT(UPPER(LEFT(d, 1)), LOWER(SUBSTRING(d, 2))) AS domain_part
FROM parts;
```
![Задание 6](4.png)
