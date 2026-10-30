# Tutorial de SQL

Guía de SQL basada en el tutorial de W3Schools, escrita completamente en español: títulos, subtítulos, explicaciones, descripciones de ejemplos y descripciones de operadores.

> **Nota sobre el código:** las sentencias SQL, los nombres de tablas y columnas, y los datos de las tablas de ejemplo se mantienen tal como están en el original (en inglés), porque los ejemplos deben ejecutarse sin cambios. Todo el texto que los rodea está en español.

> Los botones **Compartir**, **Get your own SQL Server** y los editores interactivos "Try it Yourself" de la página original no pueden reproducirse en Markdown. Los ejemplos se muestran como código.

---

## Índice

1. [Introducción a SQL](#1-introducción-a-sql)
2. [Sintaxis de SQL](#2-sintaxis-de-sql)
3. [Sentencia SQL SELECT](#3-sentencia-sql-select)
4. [Sentencia SQL SELECT DISTINCT](#4-sentencia-sql-select-distinct)
5. [Palabra clave SQL ORDER BY](#5-palabra-clave-sql-order-by)
6. [Operador SQL AND](#6-operador-sql-and)
7. [Operador SQL OR](#7-operador-sql-or)
8. [Operador SQL NOT](#8-operador-sql-not)
9. [Sentencia SQL INSERT INTO](#9-sentencia-sql-insert-into)
10. [Valores NULL en SQL](#10-valores-null-en-sql)
11. [Sentencia SQL UPDATE](#11-sentencia-sql-update)
12. [Sentencia SQL DELETE](#12-sentencia-sql-delete)
13. [SQL SELECT TOP, LIMIT y FETCH FIRST](#13-sql-select-top-limit-y-fetch-first)
14. [Funciones de agregación de SQL](#14-funciones-de-agregación-de-sql)
15. [Función SQL MIN()](#15-función-sql-min)
16. [Función SQL MAX()](#16-función-sql-max)
17. [Función SQL COUNT()](#17-función-sql-count)
18. [Función SQL SUM()](#18-función-sql-sum)
19. [Función SQL AVG()](#19-función-sql-avg)
20. [Operador SQL LIKE](#20-operador-sql-like)
21. [Comodines de SQL](#21-comodines-de-sql)
22. [Operador SQL IN](#22-operador-sql-in)
23. [Operador SQL BETWEEN](#23-operador-sql-between)
24. [Alias en SQL](#24-alias-en-sql)
25. [Uniones en SQL (Joins)](#25-uniones-en-sql-joins)
26. [SQL INNER JOIN](#26-sql-inner-join)
27. [SQL LEFT JOIN](#27-sql-left-join)
28. [SQL RIGHT JOIN](#28-sql-right-join)
29. [SQL FULL JOIN](#29-sql-full-join)
30. [SQL Self Join (unión consigo misma)](#30-sql-self-join-unión-consigo-misma)
31. [Operador SQL UNION](#31-operador-sql-union)
32. [Operador SQL UNION ALL](#32-operador-sql-union-all)
33. [Sentencia SQL GROUP BY](#33-sentencia-sql-group-by)
34. [Cláusula SQL HAVING](#34-cláusula-sql-having)
35. [Operador SQL EXISTS](#35-operador-sql-exists)
36. [Operador SQL ANY](#36-operador-sql-any)
37. [Operador SQL ALL](#37-operador-sql-all)
38. [Sentencia SQL SELECT INTO](#38-sentencia-sql-select-into)
39. [Sentencia SQL INSERT INTO SELECT](#39-sentencia-sql-insert-into-select)
40. [Expresión SQL CASE](#40-expresión-sql-case)
41. [Funciones SQL para NULL](#41-funciones-sql-para-null)
42. [Procedimientos almacenados en SQL](#42-procedimientos-almacenados-en-sql)
43. [Comentarios en SQL](#43-comentarios-en-sql)
44. [Operadores de SQL](#44-operadores-de-sql)
45. [Tablas de demostración](#tablas-de-demostración)

> **Nota:** las tablas de demostración que el original repite en cada capítulo se reúnen una sola vez en [Tablas de demostración](#tablas-de-demostración). Las tablas que cambian entre capítulos se muestran en su capítulo.

---

## 1. Introducción a SQL

### ¿Qué es SQL?

SQL es un lenguaje estándar para acceder a bases de datos y manipularlas.

- SQL significa **Structured Query Language** (Lenguaje de Consulta Estructurado)
- SQL permite acceder a bases de datos y manipularlas
- SQL se convirtió en estándar del American National Standards Institute (ANSI) en 1986, y de la International Organization for Standardization (ISO) en 1987

### ¿Qué puede hacer SQL?

- SQL puede ejecutar consultas (queries) contra una base de datos
- SQL puede recuperar datos de una base de datos
- SQL puede insertar registros en una base de datos
- SQL puede actualizar registros en una base de datos
- SQL puede eliminar registros de una base de datos
- SQL puede crear nuevas bases de datos
- SQL puede crear nuevas tablas en una base de datos
- SQL puede crear procedimientos almacenados (stored procedures) en una base de datos
- SQL puede crear vistas (views) en una base de datos
- SQL puede establecer permisos sobre tablas, procedimientos y vistas

### SQL es un estándar... PERO...

Aunque SQL es un estándar ANSI/ISO, existen diferentes versiones del lenguaje SQL.

Sin embargo, para ser compatibles con el estándar ANSI, todas soportan al menos los comandos principales (como `SELECT`, `UPDATE`, `DELETE`, `INSERT`, `WHERE`) de manera similar.

**Nota:** la mayoría de los programas de bases de datos SQL también tienen sus propias extensiones propietarias, además del estándar SQL.

### Usar SQL en tu sitio web

Para construir un sitio web que muestre datos de una base de datos, se necesita:

- Un programa de base de datos RDBMS (por ejemplo, MS Access, SQL Server, MySQL)
- Usar un lenguaje de scripting del lado del servidor, como PHP o ASP
- Usar SQL para obtener los datos que se quieren
- Usar HTML / CSS para dar estilo a la página

### RDBMS

RDBMS significa **Relational Database Management System** (Sistema de Gestión de Bases de Datos Relacionales).

RDBMS es la base de SQL y de todos los sistemas de bases de datos modernos, como MS SQL Server, IBM DB2, Oracle, MySQL y Microsoft Access.

Los datos en un RDBMS se almacenan en objetos de base de datos llamados **tablas**. Una tabla es una colección de datos relacionados y consta de columnas y filas.

Observa la tabla "Customers":

### Ejemplo

```sql
SELECT * FROM Customers;
```

Las columnas de la tabla "Customers" son CustomerID, CustomerName, ContactName, Address, City, PostalCode y Country. Una **columna** es una entidad vertical en una tabla.

Un **registro** (record), también llamado **fila** (row), es cada entrada individual que existe en una tabla. Por ejemplo, hay 91 registros en la tabla Customers anterior. Un registro es una entidad horizontal en una tabla.

---

## 2. Sintaxis de SQL

### Sentencias SQL

La mayoría de las acciones que se realizan en una base de datos se hacen con sentencias SQL.

Las sentencias SQL están formadas por palabras clave fáciles de entender.

La siguiente sentencia SQL selecciona todos los registros de la tabla "Customers":

### Ejemplo

Seleccionar todos los registros de la tabla Customers:

```sql
SELECT * FROM Customers;
```

En este tutorial se explican todas las sentencias SQL.

### Tablas de una base de datos

Una base de datos suele contener una o más tablas. Cada tabla se identifica por un nombre (por ejemplo, "Customers" u "Orders") y contiene registros (filas) con datos.

En este tutorial se usa la conocida base de datos de ejemplo Northwind (incluida en MS Access y MS SQL Server).

A continuación hay una selección de la tabla [**Customers**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

La tabla anterior contiene cinco registros (uno por cada cliente) y siete columnas (CustomerID, CustomerName, ContactName, Address, City, PostalCode y Country).

### Ten en cuenta que...

- Las palabras clave de SQL **NO distinguen mayúsculas de minúsculas**: `select` es lo mismo que `SELECT`

En este tutorial todas las palabras clave de SQL se escriben en mayúsculas.

### ¿Punto y coma después de las sentencias SQL?

Algunos sistemas de bases de datos requieren un punto y coma al final de cada sentencia SQL.

El punto y coma es la forma estándar de separar cada sentencia SQL en los sistemas de bases de datos que permiten ejecutar más de una sentencia SQL en la misma llamada al servidor.

En este tutorial se usa punto y coma al final de cada sentencia SQL.

### Algunos de los comandos SQL más importantes

- `SELECT` - extrae datos de una base de datos
- `UPDATE` - actualiza datos en una base de datos
- `DELETE` - elimina datos de una base de datos
- `INSERT INTO` - inserta nuevos datos en una base de datos
- `CREATE DATABASE` - crea una nueva base de datos
- `ALTER DATABASE` - modifica una base de datos
- `CREATE TABLE` - crea una nueva tabla
- `ALTER TABLE` - modifica una tabla
- `DROP TABLE` - elimina una tabla
- `CREATE INDEX` - crea un índice (clave de búsqueda)
- `DROP INDEX` - elimina un índice

---

## 3. Sentencia SQL SELECT

### La sentencia SQL SELECT

La sentencia `SELECT` se usa para seleccionar datos de una base de datos.

### Ejemplo

Devolver datos de la tabla Customers:

```sql
SELECT CustomerName, City FROM Customers;
```

### Sintaxis de SELECT

```sql
SELECT column1, column2, ...
FROM table_name;
```

Aquí, *column1, column2, ...* son los **nombres de las columnas** de la tabla de la que se quieren seleccionar datos.

*table_name* representa el **nombre de la tabla** de la que se quieren seleccionar datos.

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Seleccionar TODAS las columnas

Para seleccionar TODAS las columnas sin especificar cada nombre, se usa la sintaxis `SELECT *`:

### Ejemplo

Seleccionar TODAS las columnas de la tabla "Customers":

```sql
SELECT * FROM Customers;
```

---

## 4. Sentencia SQL SELECT DISTINCT

### La sentencia SQL SELECT DISTINCT

La sentencia `SELECT DISTINCT` se usa para devolver solo valores distintos (únicos).

En una tabla, una columna puede contener varios valores duplicados, y a veces se quieren listar solo los valores únicos.

### Ejemplo

Seleccionar todos los países distintos (únicos) de la tabla "Customers":

```sql
SELECT DISTINCT Country FROM Customers;
```

### Sintaxis de SELECT DISTINCT

```sql
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Ejemplo de SELECT sin DISTINCT

Si se omite la palabra clave `DISTINCT`, la sentencia SQL devuelve el valor de "Country" de todos los registros de la tabla "Customers":

### Ejemplo

```sql
SELECT Country FROM Customers;
```

### Contar valores distintos

Al usar la función `COUNT()` con la palabra clave `DISTINCT`, se puede contar el número de países únicos.

### Ejemplo

```sql
SELECT COUNT(DISTINCT Country) FROM Customers;
```

**Nota:** `COUNT(DISTINCT column_name)` no es compatible con bases de datos Microsoft Access.

Esta es una solución alternativa para MS Access:

### Ejemplo

```sql
SELECT Count(*) AS DistinctCountries
FROM (SELECT DISTINCT Country FROM Customers);
```

Más adelante en este tutorial se aprende más sobre la función `COUNT()`.

### Operadores en la cláusula WHERE

Se pueden usar otros operadores además del operador `=` para filtrar la búsqueda.

### Ejemplo

Seleccionar todos los clientes con un CustomerID mayor que 80:

```sql
SELECT * FROM Customers
WHERE CustomerID > 80;
```

---

## 5. Palabra clave SQL ORDER BY

### El SQL ORDER BY

La palabra clave `ORDER BY` se usa para ordenar el conjunto de resultados (result-set) de forma ascendente o descendente.

`ORDER BY` ordena el conjunto de resultados de forma ascendente (`ASC`) por defecto.

### Ejemplo

Ordenar los productos del precio más bajo al más alto:

```sql
SELECT * FROM Products
ORDER BY Price;
```

### Sintaxis de ORDER BY

```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1, column2, ... ASC|DESC;
```

### Base de datos de demostración

Se usa la tabla [Products](#products).

### ORDER BY DESC

Para ordenar los registros de forma descendente se usa la palabra clave `DESC`.

### Ejemplo

Ordenar los productos del precio más alto al más bajo:

```sql
SELECT * FROM Products
ORDER BY Price DESC;
```

### Ordenar alfabéticamente

Para valores de tipo texto (string), `ORDER BY` ordena los valores de la columna alfabéticamente:

### Ejemplo

Ordenar la columna ProductName alfabéticamente:

```sql
SELECT * FROM Products
ORDER BY ProductName;
```

### Alfabéticamente DESC

Para ordenar los valores de texto de una columna de forma descendente se usa la palabra clave `DESC`:

### Ejemplo

Ordenar la columna ProductName alfabéticamente en orden descendente:

```sql
SELECT * FROM Products
ORDER BY ProductName DESC;
```

### ORDER BY con varias columnas

La siguiente sentencia SQL selecciona todos los clientes de la tabla "Customers" y los ordena por las columnas "Country" y "CustomerName".

Esto significa que primero ordena por Country y, si algunos registros tienen el mismo Country, los ordena por CustomerName:

### Ejemplo

```sql
SELECT * FROM Customers
ORDER BY Country, CustomerName;
```

### Combinar ASC y DESC

La siguiente sentencia SQL selecciona todos los clientes de la tabla "Customers" y los ordena de forma ASCENDENTE por "Country" y DESCENDENTE por "CustomerName":

### Ejemplo

```sql
SELECT * FROM Customers
ORDER BY Country ASC, CustomerName DESC;
```

---

## 6. Operador SQL AND

### El operador SQL AND

La cláusula `WHERE` puede contener uno o varios operadores `AND`.

El operador `AND` se usa para filtrar registros según más de una condición.

**Nota:** el operador `AND` muestra un registro si **todas** las condiciones son TRUE (verdaderas).

La siguiente sentencia SQL selecciona todos los clientes de Spain cuyo nombre empieza con la letra 'G':

### Ejemplo

Seleccionar todos los clientes donde Country es "Spain" Y CustomerName empieza con la letra 'G':

```sql
SELECT *
FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%';
```

### Sintaxis de AND

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND condition3 ...;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Todas las condiciones deben ser verdaderas

La siguiente sentencia SQL selecciona todos los clientes donde Country es "Brazil" Y City es "Rio de Janeiro" Y CustomerID es mayor que 50:

### Ejemplo

```sql
SELECT * FROM Customers
WHERE Country = 'Brazil'
AND City = 'Rio de Janeiro'
AND CustomerID > 50;
```

### AND vs. OR

El operador `AND` muestra un registro si **todas** las condiciones son TRUE.

El operador `OR` muestra un registro si **alguna** de las condiciones es TRUE.

### Combinar AND y OR

También se pueden combinar los operadores `AND` y `OR`.

La siguiente sentencia SQL selecciona todos los clientes de Spain cuyo nombre empieza con "G" o con "R" (asegúrate de usar paréntesis para obtener el resultado correcto):

### Ejemplo

Seleccionar todos los clientes españoles cuyo nombre empieza con "G" o con "R":

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

Sin paréntesis, la sentencia SQL anterior devolverá todos los clientes de Spain cuyo nombre empieza con "G", *más* todos los clientes cuyo nombre empieza con "R", sin importar el valor de Country:

### Ejemplo

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';
```

---

## 7. Operador SQL OR

### El operador SQL OR

La cláusula `WHERE` puede contener uno o más operadores `OR`.

El operador `OR` se usa para filtrar registros según más de una condición.

**Nota:** el operador `OR` muestra un registro si **alguna** de las condiciones es TRUE.

La siguiente sentencia SQL selecciona todos los clientes de Germany O Spain:

### Ejemplo

Seleccionar todos los clientes donde Country es "Germany" O "Spain":

```sql
SELECT *
FROM Customers
WHERE Country = 'Germany' OR Country = 'Spain';
```

### Sintaxis de OR

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3 ...;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Al menos una condición debe ser verdadera

La siguiente sentencia SQL selecciona todos los clientes donde City es "Berlin", O CustomerName empieza con la letra "G", O Country es "Norway":

### Ejemplo

```sql
SELECT * FROM Customers
WHERE City = 'Berlin' OR CustomerName LIKE 'G%' OR Country = 'Norway';
```

### AND vs. OR

El operador `AND` muestra un registro si **todas** las condiciones son TRUE.

El operador `OR` muestra un registro si **alguna** de las condiciones es TRUE.

### Combinar AND y OR

También se pueden combinar los operadores `AND` y `OR`.

La siguiente sentencia SQL selecciona todos los clientes de Spain cuyo nombre empieza con "G" o con "R" (asegúrate de usar paréntesis para obtener el resultado correcto):

### Ejemplo

Seleccionar todos los clientes españoles cuyo nombre empieza con "G" o con "R":

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

Sin paréntesis, la sentencia SQL anterior devolverá todos los clientes de Spain cuyo nombre empieza con "G", *más* todos los clientes cuyo nombre empieza con "R", sin importar el valor de Country:

### Ejemplo

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';
```

---

## 8. Operador SQL NOT

### El operador NOT

El operador `NOT` se usa en la cláusula `WHERE` para devolver todos los registros que NO cumplen los criterios especificados. Invierte el resultado de una condición de verdadero a falso y viceversa.

La siguiente sentencia SQL selecciona todos los clientes que NO son de Spain:

### Ejemplo

Seleccionar solo los clientes que NO son de Spain:

```sql
SELECT * FROM Customers
WHERE NOT Country = 'Spain';
```

En el ejemplo anterior, el operador `NOT` se usa en combinación con el operador `=`.

El operador `NOT` también se usa en combinación con otros operadores para excluir datos, como:

- `NOT LIKE`
- `NOT BETWEEN`
- `NOT IN`
- `IS NOT NULL`
- `NOT EXISTS`

### Sintaxis de NOT

```sql
SELECT column1, column2, ...
FROM table_name
WHERE NOT condition;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### El operador NOT LIKE

El operador `NOT LIKE` se usa en la cláusula `WHERE` para excluir filas que coinciden con un patrón de caracteres especificado.

Hay dos comodines (wildcards) que se usan a menudo junto con `NOT LIKE`:

- Un signo de porcentaje `%` - representa cero, uno o varios caracteres
- Un guion bajo `_` - representa un solo carácter

La siguiente sentencia SQL selecciona todos los clientes cuyo nombre NO empieza con la letra "A":

### Ejemplo

Seleccionar los clientes cuyo nombre no empieza con la letra 'A':

```sql
SELECT * FROM Customers
WHERE CustomerName NOT LIKE 'A%';
```

### El operador NOT BETWEEN

El operador `NOT BETWEEN` se usa en la cláusula `WHERE` para seleccionar filas cuyo valor queda fuera de un rango inclusivo especificado.

`NOT BETWEEN` puede usarse con valores numéricos, de texto o de fecha.

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que NO está entre 10 y 60:

### Ejemplo

Seleccionar los clientes con un CustomerID que no está entre 10 y 60:

```sql
SELECT * FROM Customers
WHERE CustomerID NOT BETWEEN 10 AND 60;
```

### El operador NOT IN

El operador `NOT IN` se usa en la cláusula `WHERE` para excluir filas que coinciden con cualquier valor de una lista especificada o del resultado de una subconsulta (subquery).

La siguiente sentencia SQL selecciona todos los clientes con City NOT IN "Paris" o "London":

### Ejemplo

Seleccionar los clientes que no son de Paris ni de London:

```sql
SELECT * FROM Customers
WHERE City NOT IN ('Paris', 'London');
```

### NOT mayor que

La condición "NOT mayor que" se expresa con el operador `NOT` junto con el operador estándar mayor o igual que (`>=`).

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que no es mayor que 50:

### Ejemplo

Seleccionar los clientes con un CustomerId que no es mayor que 50:

```sql
SELECT * FROM Customers
WHERE NOT CustomerID > 50;
```

### NOT menor que

La condición "NOT menor que" se expresa con el operador `NOT` junto con el operador estándar menor o igual que (`<=`).

La siguiente sentencia SQL selecciona todos los clientes con un CustomerID que no es menor que 50:

### Ejemplo

Seleccionar los clientes con un CustomerID que no es menor que 50:

```sql
SELECT * FROM Customers
WHERE NOT CustomerId < 50;
```

---

## 9. Sentencia SQL INSERT INTO

### La sentencia SQL INSERT INTO

La sentencia `INSERT INTO` se usa para insertar nuevos registros en una tabla.

Es posible escribir la sentencia `INSERT INTO` de dos maneras:

### Sintaxis 1

Especificar tanto los nombres de las columnas como los valores a insertar:

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

### Sintaxis 2

Si se insertan valores para TODAS las columnas de la tabla, se pueden omitir los nombres de las columnas.

Sin embargo, el orden de los valores debe ser el mismo que el orden de las columnas en la tabla:

```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

### Base de datos de demostración

A continuación hay una selección de la tabla [**Customers**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_customers) usada en los ejemplos:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 89 | White Clover Markets | Karl Jablonski | 305 - 14th Ave. S. Suite 3B | Seattle | 98128 | USA |
| 90 | Wilman Kala | Matti Karttunen | Keskuskatu 45 | Helsinki | 21240 | Finland |
| 91 | Wolski | Zbyszek | ul. Filtrowa 68 | Walla | 01-012 | Poland |

### Ejemplo de INSERT INTO

Aquí se insertan valores para TODAS las columnas de la tabla, por lo que se omiten los nombres de las columnas.

La siguiente sentencia SQL inserta un nuevo registro en la tabla "Customers":

### Ejemplo

```sql
INSERT INTO Customers
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```

El último registro de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 92 | Cardinal | Tom B. Erichsen | Skagen 21 | Stavanger | 4006 | Norway |

**¡Observa que no se insertó ningún número en el campo CustomerID!**

La columna CustomerID es un campo de [auto-increment](https://www.w3schools.com/sql/sql_autoincrement.asp) (autoincremento) y se genera automáticamente cuando se inserta un nuevo registro.

### Insertar datos solo en columnas específicas

Aquí se insertan valores solo en algunas columnas específicas de la tabla.

La siguiente sentencia SQL inserta un nuevo registro, pero solo inserta datos en las columnas "CustomerName", "City" y "Country" (CustomerID se actualizará automáticamente):

### Ejemplo

```sql
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');
```

El último registro de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 92 | Cardinal | null | null | Stavanger | null | Norway |

### Insertar varias filas

Para insertar varias filas de datos se usa la misma sentencia `INSERT INTO`, pero con múltiples valores:

La siguiente sentencia SQL inserta tres nuevos registros en la tabla "Customers":

### Ejemplo

```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES
('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway'),
('Greasy Burger', 'Per Olsen', 'Gateveien 15', 'Sandnes', '4306', 'Norway'),
('Tasty Tee', 'Finn Egan', 'Streetroad 19B', 'Liverpool', 'L1 0AA', 'UK');
```

---

## 10. Valores NULL en SQL

### ¿Qué es un valor NULL?

Si un campo de una tabla es opcional, es posible insertar o actualizar un registro sin añadir ningún valor a ese campo. De esta forma, el campo se guarda con un valor `NULL`.

Un valor `NULL` representa un dato desconocido, faltante o no aplicable en un campo de una base de datos. No es un valor en sí mismo, sino un marcador de posición que indica la ausencia de datos.

**Nota:** un valor `NULL` es diferente de cero (0) o de una cadena vacía (''). Un campo con valor `NULL` es uno que se dejó en blanco al crear el registro.

### ¿Cómo comprobar valores NULL?

No es posible comprobar valores NULL con operadores de comparación, como =, < o <>.

En su lugar hay que usar los operadores `IS NULL` e `IS NOT NULL`.

### Sintaxis de IS NULL

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NULL;
```

### Sintaxis de IS NOT NULL

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NOT NULL;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### El operador IS NULL

El operador `IS NULL` se usa para comprobar valores vacíos (valores NULL).

La siguiente sentencia SQL lista todos los clientes con un valor NULL en el campo "Address":

### Ejemplo

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NULL;
```

**Tip:** usa siempre `IS NULL` para buscar valores NULL.

### El operador IS NOT NULL

El operador `IS NOT NULL` se usa para comprobar valores no vacíos (valores NOT NULL).

La siguiente sentencia SQL lista todos los clientes con un valor en el campo "Address":

### Ejemplo

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NOT NULL;
```

---

## 11. Sentencia SQL UPDATE

### La sentencia SQL UPDATE

La sentencia `UPDATE` se usa para actualizar o modificar uno o más registros de una tabla.

### Sintaxis de UPDATE

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

**Nota:** ¡ten cuidado al actualizar registros de una tabla! Fíjate en la cláusula `WHERE` de la sentencia `UPDATE`. La cláusula `WHERE` especifica qué registro(s) se deben actualizar. Si se omite la cláusula `WHERE`, ¡se actualizarán todos los registros de la tabla!

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Actualizar una tabla

La siguiente sentencia SQL actualiza el registro con CustomerID = 1, con una nueva persona de contacto Y una nueva ciudad.

### Ejemplo

```sql
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City= 'Frankfurt'
WHERE CustomerID = 1;
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Alfred Schmidt | Obere Str. 57 | Frankfurt | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Actualizar varios registros

La cláusula `WHERE` determina qué registros se actualizarán.

La siguiente sentencia SQL actualizará ContactName a "Juan" en TODOS los registros donde Country es "Mexico":

### Ejemplo

```sql
UPDATE Customers
SET ContactName='Juan'
WHERE Country='Mexico';
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Alfred Schmidt | Obere Str. 57 | Frankfurt | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Juan | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Juan | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### ¡Advertencia al actualizar!

Ten cuidado al actualizar registros. Si se omite la cláusula `WHERE`, ¡TODOS los registros se actualizarán!

La siguiente sentencia SQL actualizará ContactName a "Juan" en TODOS los registros:

### Ejemplo

```sql
UPDATE Customers
SET ContactName='Juan';
```

---

## 12. Sentencia SQL DELETE

### La sentencia SQL DELETE

La sentencia `DELETE` se usa para eliminar registros existentes de una tabla.

### Sintaxis de DELETE

```sql
DELETE FROM table_name WHERE condition;
```

**Nota:** ¡ten cuidado al eliminar registros de una tabla! Fíjate en la cláusula `WHERE` de la sentencia `DELETE`. La cláusula `WHERE` especifica qué registro(s) se deben eliminar. Si se omite la cláusula `WHERE`, ¡se eliminarán todos los registros de la tabla!

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Ejemplo de SQL DELETE

La siguiente sentencia SQL elimina al cliente "Alfreds Futterkiste" de la tabla "Customers":

### Ejemplo

```sql
DELETE FROM Customers WHERE CustomerName='Alfreds Futterkiste';
```

La selección de la tabla "Customers" quedará así:

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |
| 5 | Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Sweden |

### Eliminar todos los registros

Es posible eliminar todos los registros de una tabla sin eliminar la tabla. Esto significa que la estructura de la tabla, los atributos y los índices permanecen intactos.

### Sintaxis

```sql
DELETE FROM table_name;
```

La siguiente sentencia SQL elimina TODOS los registros de la tabla "Customers", sin eliminar la tabla:

### Ejemplo

```sql
DELETE FROM Customers;
```

### Eliminar una tabla

Para eliminar la tabla por completo se usa la sentencia `DROP TABLE`:

### Sintaxis

```sql
DROP TABLE table_name;
```

La siguiente sentencia SQL elimina la tabla "Customers" completa:

### Ejemplo

Eliminar la tabla "Customers" completa:

```sql
DROP TABLE Customers;
```

---

## 13. SQL SELECT TOP, LIMIT y FETCH FIRST

### La cláusula SQL SELECT TOP

La cláusula `SELECT TOP` se usa para limitar el número de registros que se devuelven.

La cláusula `SELECT TOP` es útil en tablas grandes con miles de registros. Devolver un gran número de registros puede afectar el rendimiento.

La siguiente sentencia SQL selecciona solo los primeros 3 registros de la tabla "Customers":

### Ejemplo

Seleccionar solo los primeros 3 registros de la tabla Customers:

```sql
SELECT TOP 3 * FROM Customers;
```

**Nota:** no todos los sistemas de bases de datos soportan la cláusula `SELECT TOP`. MySQL soporta la cláusula `LIMIT` para seleccionar un número limitado de registros, mientras que Oracle usa `FETCH FIRST n ROWS ONLY`.

### Sintaxis para SQL Server / MS Access

```sql
SELECT TOP number|percent column_name(s)
FROM table_name
WHERE condition;
```

### Sintaxis para MySQL

```sql
SELECT column_name(s)
FROM table_name
WHERE condition
LIMIT number;
```

### Sintaxis para Oracle 12+

```sql
SELECT column_name(s)
FROM table_name
ORDER BY column_name(s)
FETCH FIRST number ROWS ONLY;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### MySQL - La cláusula LIMIT

La siguiente sentencia SQL muestra el ejemplo equivalente para MySQL:

### Ejemplo

Seleccionar los primeros 3 registros de la tabla Customers:

```sql
SELECT * FROM Customers
LIMIT 3;
```

### Oracle - La cláusula FETCH FIRST

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

### Ejemplo

Seleccionar los primeros 3 registros de la tabla Customers:

```sql
SELECT * FROM Customers
FETCH FIRST 3 ROWS ONLY;
```

### Ejemplo de SQL TOP PERCENT

Aquí se usa la cláusula `SELECT TOP` con la sintaxis de porcentaje.

La siguiente sentencia SQL selecciona el primer 50% de los registros de la tabla "Customers" (para SQL Server/MS Access):

### Ejemplo

```sql
SELECT TOP 50 PERCENT * FROM Customers;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

### Ejemplo

```sql
SELECT * FROM Customers
FETCH FIRST 50 PERCENT ROWS ONLY;
```

### SELECT TOP con WHERE

La siguiente sentencia SQL selecciona los primeros tres registros de la tabla "Customers" donde Country es "Germany" (para SQL Server/MS Access):

### Ejemplo

```sql
SELECT TOP 3 * FROM Customers
WHERE Country = 'Germany';
```

La siguiente sentencia SQL muestra el ejemplo equivalente para MySQL:

### Ejemplo

```sql
SELECT * FROM Customers
WHERE Country = 'Germany'
LIMIT 3;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

### Ejemplo

```sql
SELECT * FROM Customers
WHERE Country = 'Germany'
FETCH FIRST 3 ROWS ONLY;
```

### SELECT TOP y ORDER BY

Se añade la palabra clave `ORDER BY` cuando se quiere ordenar el resultado y devolver los primeros 3 registros del resultado ordenado.

Para SQL Server y MS Access:

### Ejemplo

Ordenar el resultado en orden alfabético inverso por CustomerName y devolver los primeros 3 registros:

```sql
SELECT TOP 3 * FROM Customers
ORDER BY CustomerName DESC;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para MySQL:

### Ejemplo

```sql
SELECT * FROM Customers
ORDER BY CustomerName DESC
LIMIT 3;
```

La siguiente sentencia SQL muestra el ejemplo equivalente para Oracle:

### Ejemplo

```sql
SELECT * FROM Customers
ORDER BY CustomerName DESC
FETCH FIRST 3 ROWS ONLY;
```

---

## 14. Funciones de agregación de SQL

### Funciones de agregación de SQL

Una función de agregación (aggregate function) es una función que realiza un cálculo sobre un conjunto de valores y devuelve un único valor.

Las funciones de agregación se usan a menudo con la cláusula `GROUP BY` de la sentencia `SELECT`. La cláusula `GROUP BY` divide el conjunto de resultados en grupos de valores, y la función de agregación puede usarse para devolver un único valor por cada grupo.

Las funciones de agregación SQL más usadas son:

- `MIN()` - devuelve el valor más pequeño de una columna
- `MAX()` - devuelve el valor más grande de una columna
- `COUNT()` - devuelve el número de filas de un conjunto
- `SUM()` - devuelve la suma de una columna numérica
- `AVG()` - devuelve el valor promedio de una columna numérica

Las funciones de agregación ignoran los valores NULL (excepto `COUNT(*)`).

Las funciones anteriores se explican en los capítulos siguientes.

---

## 15. Función SQL MIN()

### La función SQL MIN()

La función `MIN()` devuelve el valor más pequeño de la columna seleccionada.

La función `MIN()` funciona con tipos de datos numéricos, de texto y de fecha.

### Ejemplo de MIN()

Devolver el precio más bajo de la columna Price, en la tabla "Products":

```sql
SELECT MIN(Price)
FROM Products;
```

### Sintaxis de MIN()

```sql
SELECT MIN(column_name)
FROM table_name
WHERE condition;
```

### Base de datos de demostración

Se usa la tabla [Products](#products).

### Asignar un nombre a la columna (alias)

Al usar `MIN()`, la columna devuelta no tendrá nombre.

Se usa la palabra clave `AS` para darle a la columna un nombre descriptivo:

### Ejemplo

```sql
SELECT MIN(Price) AS SmallestPrice
FROM Products;
```

### Usar MIN() con una columna de fecha

La siguiente sentencia SQL devuelve el BirthDate más antiguo de la columna BirthDate, en la tabla [**Employees**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_employees):

### Ejemplo

```sql
SELECT MIN(BirthDate) AS EarliestBirthdate
FROM Employees;
```

### Usar MIN() con GROUP BY

Aquí se usan la función `MIN()` y la cláusula `GROUP BY` para devolver el precio más pequeño de cada categoría de la tabla Products:

### Ejemplo

```sql
SELECT MIN(Price) AS SmallestPrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## 16. Función SQL MAX()

### La función SQL MAX()

La función `MAX()` devuelve el valor más grande de la columna seleccionada.

La función `MAX()` funciona con tipos de datos numéricos, de texto y de fecha.

### Ejemplo de MAX()

Devolver el precio más alto de la columna Price, en la tabla "Products":

```sql
SELECT MAX(Price)
FROM Products;
```

### Sintaxis de MAX()

```sql
SELECT MAX(column_name)
FROM table_name
WHERE condition;
```

### Base de datos de demostración

Se usa la tabla [Products](#products).

### Asignar un nombre a la columna (alias)

Al usar `MAX()`, la columna devuelta no tendrá nombre.

Se usa la palabra clave `AS` para darle a la columna un nombre descriptivo:

### Ejemplo

```sql
SELECT MAX(Price) AS HighestPrice
FROM Products;
```

### Usar MAX() con una columna de fecha

La siguiente sentencia SQL devuelve el BirthDate más reciente de la columna BirthDate, en la tabla [**Employees**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_employees):

### Ejemplo

```sql
SELECT MAX(BirthDate) AS LatestBirthdate
FROM Employees;
```

### Usar MAX() con GROUP BY

Aquí se usan la función `MAX()` y la cláusula `GROUP BY` para devolver el precio más alto de cada categoría de la tabla Products:

### Ejemplo

```sql
SELECT MAX(Price) AS HighestPrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## 17. Función SQL COUNT()

### La función SQL COUNT()

La función `COUNT()` devuelve el número de filas que cumplen un criterio especificado.

### Sintaxis de COUNT()

```sql
SELECT COUNT([DISTINCT] column_name | *)
FROM table_name
WHERE condition;
```

El comportamiento de `COUNT()` depende del argumento usado dentro de los paréntesis:

- `COUNT(*)` - cuenta el número total de filas de una tabla (incluyendo valores NULL)
- `COUNT(columnname)` - cuenta todos los valores no nulos de la columna
- `COUNT(DISTINCT columnname)` - cuenta solo los valores únicos y no nulos de la columna

### Usar COUNT(*)

La siguiente sentencia SQL usa `COUNT(*)` y cuenta el número total de filas de la tabla "Products" (incluirá valores NULL):

### Ejemplo

```sql
SELECT COUNT(*)
FROM Products;
```

### Base de datos de demostración

Se usa la tabla [Products](#products).

### Usar COUNT(column_name)

`COUNT(column_name)` cuenta todos los valores no nulos de la columna especificada.

La siguiente sentencia SQL cuenta todos los valores no nulos de la columna "ProductName":

### Ejemplo

```sql
SELECT COUNT(ProductName)
FROM Products;
```

### Usar COUNT(DISTINCT column_name)

Se pueden ignorar los duplicados usando la palabra clave `DISTINCT`.

`COUNT(DISTINCT column_name)` cuenta solo los valores únicos y no nulos de la columna.

Si se especifica `DISTINCT`, las filas con el mismo valor en la columna especificada se cuentan como una sola.

La siguiente sentencia SQL cuenta los valores únicos y no nulos de la columna "Price":

### Ejemplo

¿Cuántos precios *diferentes* hay en la tabla "Products"?

```sql
SELECT COUNT(DISTINCT Price)
FROM Products;
```

### Añadir una cláusula WHERE

Se puede añadir una cláusula `WHERE` para especificar condiciones:

### Ejemplo

Contar el número de productos donde Price es mayor que 20:

```sql
SELECT COUNT(ProductID)
FROM Products
WHERE Price > 20;
```

### Usar un alias

Al usar `COUNT()`, la columna devuelta no tendrá nombre. Se usa la palabra clave `AS` para darle un nombre descriptivo.

### Ejemplo

Llamar a la columna del conteo "Number of records":

```sql
SELECT COUNT(*) AS [Number of records]
FROM Products;
```

### Usar COUNT() con GROUP BY

Aquí se usan la función `COUNT()` y la cláusula `GROUP BY` para devolver el número de registros de CADA categoría de la tabla "Products":

### Ejemplo

```sql
SELECT COUNT(*) AS [Number of records], CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## 18. Función SQL SUM()

### La función SQL SUM()

La función `SUM()` se usa para calcular la suma total de los valores de una columna numérica.

La función `SUM()` ignora los valores NULL de la columna.

La siguiente sentencia SQL devuelve la suma del campo Quantity de la tabla "OrderDetails":

### Ejemplo

```sql
SELECT SUM(Quantity)
FROM OrderDetails;
```

### Sintaxis de SUM()

```sql
SELECT SUM(column_name)
FROM table_name
WHERE condition;
```

### Base de datos de demostración

Se usa la tabla [OrderDetails](#orderdetails).

### Añadir una cláusula WHERE

Se puede añadir una cláusula `WHERE` para especificar condiciones.

La siguiente sentencia SQL devuelve la suma del campo Quantity del producto con ProductID = 11, en la tabla "OrderDetails":

### Ejemplo

```sql
SELECT SUM(Quantity)
FROM OrderDetails
WHERE ProductId = 11;
```

### Usar un alias

Se le da un nombre a la columna sumada usando la palabra clave `AS`.

### Ejemplo

Llamar a la columna "total":

```sql
SELECT SUM(Quantity) AS total
FROM OrderDetails;
```

### Usar SUM() con GROUP BY

Aquí se usan la función `SUM()` y la cláusula `GROUP BY` para devolver el Quantity de CADA OrderID de la tabla "OrderDetails":

### Ejemplo

```sql
SELECT OrderID, SUM(Quantity) AS [Total Quantity]
FROM OrderDetails
GROUP BY OrderID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

### SUM() con una expresión

El parámetro dentro de la función `SUM()` también puede ser una expresión.

Si se supone que cada producto de la tabla "OrderDetails" cuesta 10 dólares, se pueden calcular las ganancias totales en dólares multiplicando cada cantidad por 10:

### Ejemplo

Usar una expresión dentro de la función `SUM()`:

```sql
SELECT SUM(Quantity * 10)
FROM OrderDetails;
```

También se puede unir (join) la tabla "OrderDetails" con la tabla "Products" para obtener el precio real, en lugar de suponer que son 10 dólares:

### Ejemplo

Unir `OrderDetails` con `Products` y usar `SUM()` para obtener el monto total:

```sql
SELECT SUM(Price * Quantity)
FROM OrderDetails
LEFT JOIN Products ON OrderDetails.ProductID = Products.ProductID;
```

Más adelante en este tutorial se aprende más sobre los [Joins](https://www.w3schools.com/sql/sql_join.asp).

---

## 19. Función SQL AVG()

### La función SQL AVG()

La función `AVG()` devuelve el valor promedio de una columna numérica.

La función `AVG()` ignora los valores NULL de la columna.

### Ejemplo

Encontrar el precio promedio de todos los productos:

```sql
SELECT AVG(Price)
FROM Products;
```

**Nota:** los valores NULL se ignoran.

### Sintaxis de AVG()

```sql
SELECT AVG(column_name)
FROM table_name
WHERE condition;
```

### Base de datos de demostración

Se usa la tabla [Products](#products).

### Añadir una cláusula WHERE

Se puede añadir una cláusula `WHERE` para especificar condiciones:

### Ejemplo

Devolver el precio promedio de los productos de la categoría 1:

```sql
SELECT AVG(Price)
FROM Products
WHERE CategoryID = 1;
```

### Usar un alias

Se le da un nombre a la columna AVG usando la palabra clave `AS`.

### Ejemplo

Llamar a la columna "average price":

```sql
SELECT AVG(Price) AS [average price]
FROM Products;
```

### Mayor que el promedio

Para listar todos los registros con un precio mayor que el promedio, se puede usar la función `AVG()` en una subconsulta (subquery):

### Ejemplo

Devolver todos los productos con un precio mayor que el precio promedio:

```sql
SELECT * FROM Products
WHERE Price > (SELECT AVG(Price) FROM Products);
```

### Usar AVG() con GROUP BY

Aquí se usan la función `AVG()` y la cláusula `GROUP BY` para devolver el precio promedio de CADA categoría de la tabla "Products":

### Ejemplo

```sql
SELECT AVG(Price) AS AveragePrice, CategoryID
FROM Products
GROUP BY CategoryID;
```

Más adelante en este tutorial se aprende más sobre la cláusula [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp).

---

## 20. Operador SQL LIKE

### El operador SQL LIKE

El operador `LIKE` se usa en una cláusula `WHERE` para buscar un patrón específico dentro de los datos de texto de una columna.

Hay dos comodines (wildcards) que se usan a menudo junto con el operador `LIKE`:

- Un signo de porcentaje `%` - representa cero, uno o varios caracteres
- Un guion bajo `_` - representa un solo carácter

La siguiente sentencia SQL selecciona todos los clientes cuyo nombre empieza con la letra "a":

### Ejemplo

Seleccionar todos los clientes cuyo nombre empieza con la letra "a":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';
```

### Sintaxis

```sql
SELECT column1, column2, ...
FROM table_name
WHERE columnN LIKE pattern;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### El comodín %

El comodín `%` representa cualquier número de caracteres, incluso cero caracteres.

### Ejemplo

Devolver todos los clientes cuya City *contiene* la secuencia de caracteres 'on':

```sql
SELECT * FROM Customers
WHERE city LIKE '%on%';
```

### El comodín _

El comodín `_` representa un solo carácter.

Puede ser cualquier carácter o número, pero cada `_` representa uno, y solo uno, carácter.

### Ejemplo

Devolver todos los clientes cuya City empieza con 'l', seguida de un carácter comodín, luego 'nd' y luego dos caracteres comodín:

```sql
SELECT * FROM Customers
WHERE city LIKE 'l_nd__';
```

### Empieza con

Para devolver los registros que empiezan con una letra o frase específica, se añade `%` al final de la letra o frase.

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con 'La':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'La%';
```

**Tip:** también se puede combinar cualquier número de condiciones usando los operadores `AND` u `OR`.

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con 'a' o empieza con 'b':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%' OR CustomerName LIKE 'b%';
```

### Termina con

Para devolver los registros que terminan con una letra o frase específica, se añade `%` al principio de la letra o frase.

### Ejemplo

Devolver todos los clientes cuyo nombre termina con 'a':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%a';
```

**Tip:** también se pueden combinar "empieza con" y "termina con":

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con "b" y termina con "s":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'b%s';
```

### Contiene

Para devolver los registros que contienen una letra o frase específica, se añade `%` antes y después de la letra o frase.

### Ejemplo

Devolver todos los clientes cuyo nombre contiene la frase 'or':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%or%';
```

### Combinar comodines

Cualquier comodín, como `%` y `_`, puede usarse en combinación con otros comodines.

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con "a" y tiene al menos 3 caracteres de longitud:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';
```

### Ejemplo

Devolver todos los clientes que tienen "r" en la segunda posición:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';
```

### Sin comodines

Si no se especifica ningún comodín, la frase debe coincidir exactamente para devolver un resultado.

### Ejemplo

Devolver todos los clientes de Spain:

```sql
SELECT * FROM Customers
WHERE Country LIKE 'Spain';
```

---

## 21. Comodines de SQL

### Caracteres comodín de SQL

Un carácter comodín (wildcard) se usa para sustituir uno o más caracteres de una cadena de texto.

Los comodines se usan con el operador [`LIKE`](https://www.w3schools.com/sql/sql_like.asp). El operador `LIKE` se usa en una cláusula `WHERE` para buscar un patrón específico en una columna.

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con la letra 'a':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';
```

### Caracteres comodín

| Símbolo | Descripción |
| :--- | :--- |
| % | Representa cero o más caracteres |
| _ | Representa un solo carácter |
| [] | Representa cualquier carácter individual dentro de los corchetes * |
| ^ | Representa cualquier carácter que no esté entre los corchetes * |
| - | Representa cualquier carácter individual dentro del rango especificado * |
| {} | Representa cualquier carácter escapado ** |

\* No soportado en bases de datos PostgreSQL ni MySQL.

\*\* Soportado solo en bases de datos Oracle.

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Usar el comodín %

El comodín `%` representa cualquier número de caracteres, incluso cero caracteres.

### Ejemplo

Devolver todos los clientes cuyo nombre termina con el patrón 'es':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%es';
```

### Ejemplo

Devolver todos los clientes cuyo nombre *contiene* el patrón 'mer':

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '%mer%';
```

### Usar el comodín _

El comodín `_` representa un solo carácter.

Puede ser cualquier carácter o número, pero cada `_` representa uno, y solo uno, carácter.

### Ejemplo

Devolver todos los clientes con una `City` que empieza con cualquier carácter, seguido de "ondon":

```sql
SELECT * FROM Customers
WHERE City LIKE '_ondon';
```

### Ejemplo

Devolver todos los clientes con una `City` que empieza con "L", seguida de cualquier 3 caracteres, y termina con "on":

```sql
SELECT * FROM Customers
WHERE City LIKE 'L___on';
```

### Usar el comodín []

El comodín `[]` devuelve un resultado si *cualquiera* de los caracteres que contiene coincide.

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con "b", "s" o "p":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '[bsp]%';
```

### Usar el comodín -

El comodín `-` permite especificar un rango de caracteres dentro del comodín `[]`.

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con "a", "b", "c", "d", "e" o "f":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '[a-f]%';
```

### Combinar comodines

Cualquier comodín, como `%` y `_`, puede usarse en combinación con otros comodines.

### Ejemplo

Devolver todos los clientes cuyo nombre empieza con "a" y tiene al menos 3 caracteres de longitud:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';
```

### Ejemplo

Devolver todos los clientes que tienen "r" en la segunda posición:

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';
```

### Sin comodín

Si no se especifica ningún comodín, la frase debe coincidir exactamente para devolver un resultado.

### Ejemplo

Devolver todos los clientes de Spain:

```sql
SELECT * FROM Customers
WHERE Country LIKE 'Spain';
```

---

## 22. Operador SQL IN

### El operador SQL IN

El operador `IN` se usa en la cláusula `WHERE` para comprobar si el valor de una columna especificada coincide con algún valor de una lista proporcionada.

El operador `IN` funciona como una abreviatura de múltiples condiciones `OR`, lo que hace las consultas más cortas y legibles.

La siguiente sentencia SQL usa el operador `IN` para seleccionar todos los clientes de Germany, France o UK:

### Ejemplo

```sql
SELECT * FROM Customers
WHERE Country IN ('Germany', 'France', 'UK');
```

La siguiente sentencia SQL usa múltiples condiciones `OR` para seleccionar todos los clientes de Germany, France o UK (mismo resultado, pero código más largo):

### Ejemplo

```sql
SELECT * FROM Customers
WHERE Country = 'Germany' OR Country = 'France' OR Country = 'UK';
```

### Sintaxis

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name IN (value1, value2, ...);
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### El operador NOT IN

Al usar el operador `NOT IN`, se devuelven todos los registros que NO coinciden con ninguno de los valores de la lista.

### Ejemplo

Devolver todos los clientes que NO son de 'Germany', 'France' ni 'UK':

```sql
SELECT * FROM Customers
WHERE Country NOT IN ('Germany', 'France', 'UK');
```

### IN (SELECT)

También se puede usar `IN` con una subconsulta (subquery) en la cláusula `WHERE`.

Con una subconsulta se pueden devolver todos los registros de la consulta principal que están presentes en el resultado de la subconsulta.

La siguiente sentencia SQL devuelve todos los clientes que también tienen un pedido en la tabla "Orders":

### Ejemplo

```sql
SELECT * FROM Customers
WHERE CustomerID IN (SELECT CustomerID FROM Orders);
```

### NOT IN (SELECT)

El resultado del ejemplo anterior devolvió 74 registros, lo que significa que hay 17 clientes que no han hecho ningún pedido.

Se comprueba si eso es correcto usando el operador `NOT IN`.

La siguiente sentencia SQL devuelve todos los clientes que NO tienen ningún pedido en la tabla "Orders":

### Ejemplo

```sql
SELECT * FROM Customers
WHERE CustomerID NOT IN (SELECT CustomerID FROM Orders);
```

---

## 23. Operador SQL BETWEEN

### El operador SQL BETWEEN

El operador `BETWEEN` se usa en la cláusula `WHERE` para seleccionar valores dentro de un rango especificado.

El rango es **inclusivo**: los valores inicial y final del rango se incluyen en los resultados.

Los valores pueden ser números, texto o fechas.

### Ejemplo

Seleccionar todos los productos con un precio entre 10 y 20:

```sql
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20;
```

### Sintaxis

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name BETWEEN value1 AND value2;
```

### Base de datos de demostración

Se usa la tabla [Products](#products).

### NOT BETWEEN

El operador `NOT BETWEEN` se usa en la cláusula `WHERE` para seleccionar valores fuera de un rango especificado.

La siguiente sentencia SQL devuelve todos los productos con un precio que NO está entre 10 y 20:

### Ejemplo

```sql
SELECT * FROM Products
WHERE Price NOT BETWEEN 10 AND 20;
```

### BETWEEN con IN

La siguiente sentencia SQL devuelve todos los productos con un precio entre 10 y 20. Además, el CategoryID debe ser 1, 2 o 3:

### Ejemplo

```sql
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20
AND CategoryID IN (1,2,3);
```

### BETWEEN con valores de texto

La siguiente sentencia SQL selecciona todos los productos con un ProductName alfabéticamente entre 'Geitost' y 'Louisiana Hot Spiced Okra':

### Ejemplo

```sql
SELECT * FROM Products
WHERE ProductName BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;
```

### NOT BETWEEN con valores de texto

La siguiente sentencia SQL selecciona todos los productos con un ProductName que NO está entre 'Geitost' y 'Louisiana Hot Spiced Okra':

### Ejemplo

```sql
SELECT * FROM Products
WHERE ProductName NOT BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;
```

### BETWEEN con fechas

El operador `BETWEEN` es útil para filtrar registros dentro de una fecha o período de tiempo específico. Hay que asegurarse de que el formato de fecha coincida con el de la base de datos (por ejemplo, 'YYYY-MM-DD').

La siguiente sentencia SQL selecciona todos los pedidos realizados en julio de 1996:

### Ejemplo

```sql
SELECT * FROM Orders
WHERE OrderDate BETWEEN '1996-07-01' AND '1996-07-31';
```

---

## 24. Alias en SQL

### Alias en SQL

Un alias se crea con la palabra clave `AS` y se usa a menudo para hacer más legible el nombre de una columna.

Un alias solo existe durante la duración de esa consulta.

### Alias para columnas

La siguiente sentencia SQL crea dos alias, uno para la columna CustomerID y otro para la columna CustomerName:

### Ejemplo

```sql
SELECT CustomerID AS ID, CustomerName AS Customer
FROM Customers;
```

### Sintaxis

Alias para una columna:

```sql
SELECT column_name AS alias_name
FROM table_name;
```

Alias para una tabla:

```sql
SELECT column_name(s)
FROM table_name AS alias_name;
```

### Base de datos de demostración

Se usa la tabla [Customers](#customers).

### Alias con espacios

Si se quiere que el alias contenga uno o más espacios, como "My Great Products", se rodea el nombre del alias con corchetes o con comillas dobles.

### Ejemplo

Usar [corchetes] para alias con espacios:

```sql
SELECT ProductName AS [My Great Products]
FROM Products;
```

O:

### Ejemplo

Usar "comillas dobles" para alias con espacios:

```sql
SELECT ProductName AS "My Great Products"
FROM Products;
```

**Nota:** algunos sistemas de bases de datos permiten tanto [] como "", y otros solo permiten uno de los dos.

### Concatenar columnas

La siguiente sentencia SQL crea un alias llamado "Address" que combina cuatro columnas (Address, PostalCode, City y Country):

### Ejemplo

```sql
SELECT CustomerName, Address + ', ' + PostalCode + ' ' + City + ', ' + Country AS Address
FROM Customers;
```

**Nota:** para que la sentencia SQL anterior funcione en MySQL, usa lo siguiente:

### Ejemplo para MySQL

```sql
SELECT CustomerName, CONCAT(Address,', ',PostalCode,', ',City,', ',Country) AS Address
FROM Customers;
```

**Nota:** para que la sentencia SQL anterior funcione en Oracle, usa lo siguiente:

### Ejemplo para Oracle

```sql
SELECT CustomerName, (Address || ', ' || PostalCode || ' ' || City || ', ' || Country) AS Address
FROM Customers;
```

### Alias para tablas

Las mismas reglas se aplican cuando se quiere usar un alias para una tabla.

### Ejemplo

Referirse a la tabla Customers como Persons:

```sql
SELECT * FROM Customers AS Persons;
```

Puede parecer inútil usar alias en tablas, pero cuando se unen tablas tiene sentido.

En el siguiente ejemplo, `c` es el alias de customers y `o` es el de orders, lo que hace la consulta más corta y fácil de leer:

### Ejemplo

```sql
SELECT c.CustomerName, o.OrderID
FROM customers AS c
JOIN orders AS o ON c.customerID = o.customerID;
```

Más adelante se aprende más sobre los [SQL Joins](https://www.w3schools.com/sql/sql_join.asp).

Los alias son útiles cuando:

- Hay más de una tabla involucrada en una consulta
- Se usan funciones en la consulta
- Los nombres de las columnas son largos o poco legibles
- Se combinan dos o más columnas

---

## 25. Uniones en SQL (Joins)

### La cláusula SQL JOIN

La cláusula `JOIN` se usa para combinar filas de dos o más tablas, basándose en una columna relacionada entre ellas.

Estos son los diferentes tipos de `JOIN` en SQL:

- `(INNER) JOIN`: devuelve solo las filas que tienen **valores coincidentes** en ambas tablas
- `LEFT (OUTER) JOIN`: devuelve **todas las filas de la tabla izquierda** y solo las filas coincidentes de la tabla derecha
- `RIGHT (OUTER) JOIN`: devuelve **todas las filas de la tabla derecha** y solo las filas coincidentes de la tabla izquierda
- `FULL (OUTER) JOIN`: devuelve **todas las filas** cuando hay una coincidencia en la tabla izquierda o en la derecha

Observa un pedido de la tabla "Orders":

| OrderID | CustomerID | OrderDate |
| :--- | :--- | :--- |
| 10308 | 2 | 1996-09-18 |

Luego, observa un cliente de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Country |
| :--- | :--- | :--- | :--- |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Mexico |

Aquí se ve que la columna "CustomerID" de la tabla "Orders" hace referencia a "CustomerID" de la tabla "Customers". La relación entre las dos tablas anteriores es la columna "CustomerID".

Entonces, se puede crear la siguiente sentencia SQL (que contiene un `INNER JOIN`), que selecciona los registros que tienen valores coincidentes en ambas tablas:

### Ejemplo

```sql
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```

y producirá algo como esto:

| OrderID | CustomerName | OrderDate |
| :--- | :--- | :--- |
| 10308 | Ana Trujillo Emparedados y helados | 1996-09-18 |
| 10365 | Antonio Moreno Taquería | 1996-11-27 |
| 10383 | Around the Horn | 1996-11-15 |
| 10355 | Around the Horn | 1996-12-16 |
| 10278 | Berglunds snabbköp | 1996-12-16 |

---

## 26. SQL INNER JOIN

### SQL INNER JOIN

`INNER JOIN` devuelve solo las filas que tienen **valores coincidentes** en ambas tablas.

**Tip:** se puede usar solo `JOIN` en lugar de `INNER JOIN`, ya que `INNER` es el tipo de join por defecto.

![SQL INNER JOIN](https://www.w3schools.com/sql/img_inner_join.png)

### Sintaxis de INNER JOIN

```sql
SELECT column_name(s)
FROM table1
INNER JOIN table2
ON table1.column_name = table2.column_name;
```

**Nota:** la sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### Ejemplo de INNER JOIN

Observa un producto de la tabla [**Products**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products):

| ProductID | ProductName | CategoryID | Price |
| :--- | :--- | :--- | :--- |
| 3 | Aniseed Syrup | 2 | 10.00 |

Y observa una fila de la tabla [**Categories**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_categories):

| CategoryID | CategoryName | Description |
| :--- | :--- | :--- |
| 2 | Condiments | Sweet and savory sauces, relishes, spreads, and seasonings |

Aquí se ve que la **columna relacionada** entre las dos tablas anteriores es la columna "CategoryID".

Ahora se crea un `INNER JOIN` entre la tabla "Products" y la tabla "Categories", mediante el campo CategoryID:

### Ejemplo

Unir "Products" y "Categories" con la palabra clave INNER JOIN:

```sql
SELECT ProductID, ProductName, CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

**Nota:** `INNER JOIN` devuelve solo las filas con coincidencia en ambas tablas. Esto significa que si hay un producto sin CategoryID, o con un CategoryID que no está presente en la tabla Categories, esa fila no se devolverá en el resultado.

### Nombrar las columnas

Es una buena práctica incluir también el nombre de la tabla al especificar columnas en los joins SQL:

### Ejemplo

Añadir el nombre de la tabla delante de los nombres de las columnas:

```sql
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

El ejemplo anterior funciona sin especificar los nombres de las tablas, porque ninguno de los nombres de columna especificados está presente en ambas tablas. Sin embargo, si se añade la columna CategoryID a la sentencia `SELECT`, se produce un error si no se especifica el nombre de la tabla, porque la columna CategoryID está presente en ambas tablas.

### JOIN o INNER JOIN

`JOIN` e `INNER JOIN` devuelven el mismo resultado.

`INNER` es el tipo de join por defecto para `JOIN`, así que al escribir `JOIN` el analizador (parser) en realidad escribe `INNER JOIN`.

### Ejemplo

JOIN es lo mismo que INNER JOIN:

```sql
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

### JOIN de varias tablas

Se pueden unir más de dos tablas añadiendo múltiples cláusulas `INNER JOIN` en la consulta.

La siguiente sentencia SQL selecciona todos los pedidos con información del cliente y del transportista (shipper):

### Ejemplo

```sql
SELECT Orders.OrderID, Customers.CustomerName, Shippers.ShipperName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
INNER JOIN Shippers ON Orders.ShipperID = Shippers.ShipperID;
```

Esta es la tabla [**Shippers**](https://www.w3schools.com/sql/trysql.asp?filename=trysql_shippers):

| ShipperID | ShipperName | Phone |
| :--- | :--- | :--- |
| 1 | Speedy Express | (503) 555-9831 |
| 2 | United Package | (503) 555-3199 |
| 3 | Federal Shipping | (503) 555-9931 |

---

## 27. SQL LEFT JOIN

### SQL LEFT JOIN

`LEFT JOIN` devuelve **todas las filas de la tabla izquierda** (table1) y solo las filas coincidentes de la tabla derecha (table2).

Si no hay coincidencia en la tabla derecha, el resultado para las columnas de la tabla derecha será NULL.

Las palabras clave `LEFT JOIN` y `LEFT OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

![SQL LEFT JOIN](https://www.w3schools.com/sql/img_left_join.png)

### Sintaxis de LEFT JOIN

```sql
SELECT column_name(s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
```

**Nota:** la sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### Base de datos de demostración

A continuación hay una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Orders":

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

Aquí se ve que la **columna relacionada** entre las dos tablas anteriores es la columna "CustomerID".

### Ejemplos de SQL LEFT JOIN

La siguiente sentencia SQL devuelve todos los clientes y sus pedidos, incluyendo los clientes que no han hecho ningún pedido:

### Ejemplo

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```

**Tip:** para encontrar solo los clientes que no han hecho ningún pedido, se añade una cláusula `WHERE` que filtre los valores NULL de la tabla derecha:

### Ejemplo

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
WHERE Orders.CustomerID IS NULL;
```

---

## 28. SQL RIGHT JOIN

### SQL RIGHT JOIN

`RIGHT JOIN` devuelve **todas las filas de la tabla derecha** (table2) y solo las filas coincidentes de la tabla izquierda (table1).

Si no hay coincidencia en la tabla izquierda, el resultado para las columnas de la tabla izquierda será NULL.

Las palabras clave `RIGHT JOIN` y `RIGHT OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

![SQL RIGHT JOIN](https://www.w3schools.com/sql/img_right_join.png)

### Sintaxis de RIGHT JOIN

```sql
SELECT column_name(s)
FROM table1
RIGHT JOIN table2
ON table1.column_name = table2.column_name;
```

**Nota:** la sintaxis combina dos tablas basándose en una **columna relacionada**, y la palabra clave `ON` se usa para especificar la condición de coincidencia.

### Base de datos de demostración

A continuación hay una selección de la tabla "Orders":

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

Y una selección de la tabla "Employees":

| EmployeeID | LastName | FirstName | BirthDate | Photo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Davolio | Nancy | 1968-12-08 | EmpID1.pic |
| 2 | Fuller | Andrew | 1952-02-19 | EmpID2.pic |
| 3 | Leverling | Janet | 1963-08-30 | EmpID3.pic |

Aquí se ve que la columna relacionada entre las dos tablas anteriores es la columna "EmployeeID".

### Ejemplo de SQL RIGHT JOIN

La siguiente sentencia SQL devolverá todos los empleados y los pedidos que hayan podido realizar:

### Ejemplo

```sql
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;
```

**Nota:** la palabra clave `RIGHT JOIN` devuelve todos los registros de la tabla derecha (Employees), incluso si no hay coincidencias en la tabla izquierda (Orders).

---

## 29. SQL FULL JOIN

### SQL FULL JOIN

`FULL JOIN` devuelve **todas las filas** cuando hay una coincidencia en la tabla izquierda o en la derecha.

Si una fila de la tabla izquierda no tiene coincidencia en la tabla derecha, el conjunto de resultados incluye los datos de la fila izquierda y valores NULL en todas las columnas de la tabla derecha.

Si una fila de la tabla derecha no tiene coincidencia en la tabla izquierda, el conjunto de resultados incluye los datos de la fila derecha y valores NULL en todas las columnas de la tabla izquierda.

Las palabras clave `FULL JOIN` y `FULL OUTER JOIN` son equivalentes: la palabra clave `OUTER` es opcional.

![SQL FULL OUTER JOIN](https://www.w3schools.com/sql/img_full_outer_join.png)

**Nota:** `FULL JOIN` puede devolver conjuntos de resultados muy grandes.

### Sintaxis de FULL JOIN

```sql
SELECT column_name(s)
FROM table1
FULL JOIN table2
ON table1.column_name = table2.column_name
WHERE condition;
```

### Base de datos de demostración

A continuación hay una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Orders":

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10308 | 2 | 7 | 1996-09-18 | 3 |
| 10309 | 37 | 3 | 1996-09-19 | 1 |
| 10310 | 77 | 8 | 1996-09-20 | 2 |

### Ejemplo de SQL FULL JOIN

La siguiente sentencia SQL selecciona todos los clientes y todos los pedidos:

### Ejemplo

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```

Una selección del conjunto de resultados puede verse así:

| CustomerName | OrderID |
| :--- | :--- |
| *Null* | 10309 |
| *Null* | 10310 |
| Alfreds Futterkiste | *Null* |
| Ana Trujillo Emparedados y helados | 10308 |
| Antonio Moreno Taquería | *Null* |

**Nota:** `FULL JOIN` devuelve todos los registros coincidentes de ambas tablas, haya o no coincidencia en la otra tabla. Así, si hay filas en "Customers" que no tienen coincidencias en "Orders", o si hay filas en "Orders" que no tienen coincidencias en "Customers", esas filas también se listarán.

---

## 30. SQL Self Join (unión consigo misma)

### Ejemplo de SQL Self Join

La siguiente sentencia SQL empareja clientes que son de la misma ciudad:

### Ejemplo

```sql
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers A, Customers B
WHERE A.CustomerID <> B.CustomerID
AND A.City = B.City
ORDER BY A.City;
```

---

## 31. Operador SQL UNION

### El operador SQL UNION

El operador `UNION` se usa para combinar el conjunto de resultados de dos o más sentencias `SELECT`.

El operador `UNION` **elimina automáticamente las filas duplicadas** del conjunto de resultados.

Requisitos para `UNION`:

- Cada sentencia `SELECT` dentro de `UNION` debe tener el mismo número de columnas
- Las columnas también deben tener tipos de datos similares
- Las columnas de cada sentencia `SELECT` también deben estar en el mismo orden

### Sintaxis de UNION

```sql
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;
```

**Nota:** los nombres de las columnas del conjunto de resultados suelen ser iguales a los nombres de las columnas de la primera sentencia `SELECT`.

### Base de datos de demostración

A continuación hay una selección de la tabla "Customers":

| CustomerID | CustomerName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitución 2222 | México D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taquería | Antonio Moreno | Mataderos 2312 | México D.F. | 05023 | Mexico |

Y una selección de la tabla "Suppliers":

| SupplierID | SupplierName | ContactName | Address | City | PostalCode | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Exotic Liquid | Charlotte Cooper | 49 Gilbert St. | London | EC1 4SD | UK |
| 2 | New Orleans Cajun Delights | Shelley Burke | P.O. Box 78934 | New Orleans | 70117 | USA |
| 3 | Grandma Kelly's Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |

### Ejemplo de SQL UNION

La siguiente sentencia SQL devuelve los países únicos (distintos) de las tablas "Customers" y "Suppliers":

### Ejemplo

```sql
SELECT Country FROM Customers
UNION
SELECT Country FROM Suppliers
ORDER BY Country;
```

**Nota:** si algunos clientes o proveedores tienen el mismo país, cada país se listará solo una vez, porque `UNION` selecciona solo valores distintos. ¡Usa [`UNION ALL`](https://www.w3schools.com/sql/sql_union_all.asp) para seleccionar también los valores duplicados!

### SQL UNION con WHERE

Aquí se añade una cláusula `WHERE` para devolver solo las ciudades únicas de Germany de las tablas "Customers" y "Suppliers":

### Ejemplo

```sql
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;
```

### Otro ejemplo de UNION

La siguiente sentencia SQL lista todos los clientes y proveedores:

### Ejemplo

```sql
SELECT 'Customer' AS Type, ContactName, City, Country
FROM Customers
UNION
SELECT 'Supplier', ContactName, City, Country
FROM Suppliers;
```

Observa el "AS Type" anterior: es un alias. Los [alias](https://www.w3schools.com/sql/sql_alias.asp) se usan para darle a una columna un nombre temporal. Aquí se ha creado una columna temporal llamada "Type", que indica si la persona de contacto es un "Customer" o un "Supplier".

---

## 32. Operador SQL UNION ALL

### El operador SQL UNION ALL

El operador `UNION ALL` se usa para combinar el conjunto de resultados de dos o más sentencias `SELECT`.

El operador `UNION ALL` incluye todas las filas de cada sentencia, **incluyendo los duplicados**.

Requisitos para `UNION ALL`:

- Cada sentencia `SELECT` dentro de `UNION ALL` debe tener el mismo número de columnas
- Las columnas también deben tener tipos de datos similares
- Las columnas de cada sentencia `SELECT` también deben estar en el mismo orden

### Sintaxis de UNION ALL

```sql
SELECT column_name(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;
```

**Nota:** los nombres de las columnas del conjunto de resultados suelen ser iguales a los nombres de las columnas de la primera sentencia `SELECT`.

### Base de datos de demostración

Se usan las mismas tablas "Customers" y "Suppliers" del capítulo anterior ([Operador SQL UNION](#31-operador-sql-union)).

### Ejemplo de SQL UNION ALL

La siguiente sentencia SQL devuelve todos los países (también los valores duplicados) de las tablas "Customers" y "Suppliers":

### Ejemplo

```sql
SELECT Country FROM Customers
UNION ALL
SELECT Country FROM Suppliers
ORDER BY Country;
```

### SQL UNION ALL con WHERE

Aquí se añade una cláusula `WHERE` para devolver todas las ciudades de Germany de las tablas "Customers" y "Suppliers":

### Ejemplo

```sql
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION ALL
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;
```

---

## 33. Sentencia SQL GROUP BY

### La sentencia SQL GROUP BY

La sentencia `GROUP BY` agrupa filas que tienen los mismos valores en filas resumen, como "Encontrar el número de clientes de cada país".

La sentencia `GROUP BY` se usa casi siempre junto con funciones de agregación, como `COUNT()`, `MAX()`, `MIN()`, `SUM()` y `AVG()`, para realizar cálculos sobre cada grupo.

### Sintaxis de GROUP BY

```sql
SELECT column1, aggregate_function(column2), column3, ...
FROM table_name
WHERE condition
GROUP BY column1, column3
ORDER BY column_name;
```

### Base de datos de demostración

A continuación hay una selección de la tabla "Customers" de la base de datos de ejemplo Northwind: ver [Customers](#customers).

### Ejemplos de SQL GROUP BY

La siguiente sentencia SQL devuelve el número de clientes de cada país:

### Ejemplo

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country;
```

La siguiente sentencia SQL devuelve el número de clientes de cada país, ordenado de mayor a menor:

### Ejemplo

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
ORDER BY COUNT(CustomerID) DESC;
```

### Base de datos de demostración

A continuación hay una selección de la tabla "Orders" de la base de datos de ejemplo Northwind:

| OrderID | CustomerID | EmployeeID | OrderDate | ShipperID |
| :--- | :--- | :--- | :--- | :--- |
| 10248 | 90 | 5 | 1996-07-04 | 3 |
| 10249 | 81 | 6 | 1996-07-05 | 1 |
| 10250 | 34 | 4 | 1996-07-08 | 2 |

Y una selección de la tabla "Shippers":

| ShipperID | ShipperName |
| :--- | :--- |
| 1 | Speedy Express |
| 2 | United Package |
| 3 | Federal Shipping |

### Ejemplo de GROUP BY con JOIN

La siguiente sentencia SQL devuelve el número de pedidos enviados por cada transportista (shipper):

### Ejemplo

```sql
SELECT Shippers.ShipperName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
LEFT JOIN Shippers
ON Orders.ShipperID = Shippers.ShipperID
GROUP BY ShipperName;
```

---

## 34. Cláusula SQL HAVING

### La cláusula SQL HAVING

La cláusula `HAVING` se usa para filtrar los resultados de una consulta `GROUP BY` basándose en funciones de agregación.

A diferencia de la cláusula `WHERE`, que filtra filas individuales antes de agrupar, la cláusula `HAVING` filtra grupos **después** de que se ha realizado la agregación.

### Sintaxis de HAVING

```sql
SELECT column1, aggregate_function(column2), column3, ...
FROM table_name
WHERE condition
GROUP BY column1, column3
HAVING condition -- The condition on grouped data
ORDER BY column_name;
```

### Base de datos de demostración

A continuación hay una selección de la tabla "Customers" de la base de datos de ejemplo Northwind: ver [Customers](#customers).

### Ejemplos de SQL HAVING

La siguiente sentencia SQL devuelve el número de clientes de cada país, pero solo incluye los países con más de 5 clientes:

### Ejemplo

```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING