# Pit Stop

## Initialize and connect to the database

Example output of running the commands correctly:

1. `CREATE TABLE` ... `ALTER TABLE`
2. `foo.bar=#`
3. Table including `Name` and `Owner` columns. One row in the table has `pit_stop` under
   the `Name` column.
4. You are now connected to the database "pit_stop" as user "foo.bar".
5. You are connected to database "pit_stop" as user "foo.bar" via socket in "/tmp" at
   port "5432".

## Examine the database

6. Table including `Schema`, `Name`, and `Type` columns. One row in the table has
   `vehicles` under the `Name` column.
7. 7 columns
8. text
9. timestamp(3) without time zone
10. All of them are not null
11. None of them have a default value.

## Query the database with SQL

12. A list of IDs of all the vehicles in the table
13. A list of IDs and models of all vehicles in the table
14. `SELECT color, fuel, manufacturer FROM vehicles;`
15. All columns of the first 10 vehicles in the table
16. See code block below.

```sql
-- 1
SELECT id, type, date FROM vehicles LIMIT 20;
-- 2
SELECT * FROM vehicles LIMIT 5;
-- 3
SELECT date, model, color FROM vehicles;
-- 4
SELECT id, color, fuel FROM vehicles LIMIT 50;
-- 5
SELECT * FROM vehicles;
```

## Filter the results

17. All columns of vehicles that are lime-colored.
18. All columns of vehicles that use hybrid fuel and the first letter of the ID is
    A, B, C, or D.
19. All columns of vehicles with a date in the year 2020 or 2021.
20. All columns of vehicles with a type that starts with "Co", such as Coupe or
    Convertible.
21. There is no output.
22. The same as 20.
23. `LIKE` is case-sensitive. `ILIKE` is case-**i**nsensitive.
24. It substitutes 0 or more characters in the string.
25. `_` substitutes a single character.
26. See code block below.

```sql
-- 1
SELECT * FROM vehicles WHERE type = 'Hatchback';
-- 2
SELECT id, color, model FROM vehicles WHERE color = 'green';
-- 3
SELECT manufacturer, type FROM vehicles WHERE fuel = 'Electric' OR fuel = 'Diesel';
-- 4
SELECT * FROM vehicles WHERE date < '1990-01-01';
-- 5
SELECT * FROM vehicles WHERE date BETWEEN '2038-01-01' AND '2039-01-01';
-- 6
SELECT color, type FROM vehicles WHERE id LIKE 'P%';
-- 7
SELECT id, manufacturer, color, type FROM vehicles WHERE id ILIKE '%k';
-- 8
SELECT * FROM vehicles WHERE id LIKE '%11%';
```
