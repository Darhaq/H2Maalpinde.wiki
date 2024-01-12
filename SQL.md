## Relational Databases:

⭐ relational databases store information in interconnected tables

⭐ keys connect tables in a relational database 

⭐ you can query data FROM different tables in the database


## Debugging:

The * symbol allows you to select all the fields in a table. This way you can avoid typos when listing field names.

example:

```SQL
SELECT *
FROM departments
```

Line breaks are not needed for your queries to run without errors. Organizing your query into different lines makes the code easier to read by humans.

Example:

```SQL
SELECT title FROM movies
```


## Standards & Best Practices:

To explain their SQL queries, data professionals use comments.

Complete the code with double hyphens (--) to add a comment

Example:

```SQL
-- extracts movie titles
SELECT title
FROM movies
```

If you need to make comments with multiple lines, you can use  /* … */ block comments.

Complete the block comment to explain the query

Example:

```SQL
/*
This query selects the address and phone number fields
*/
SELECT address, phone
FROM customers
```

SQL code is case-insensitive for command words like SELECT and FROM. 

The code below will run without errors:
```SQL
select title
from movies
```
* The Code Playground is also case-insensitive for field and table names. This might not be the case if you write queries in a different SQL environment.


⭐ You can add comments to your code with the double hyphens (--)

⭐ You can add a block comment with /* … */ 

⭐ SQL is a case-insensitive language.



## Sorting Data:

The ORDER BY command is used to sort the extracted data in the results table.

Example:

```SQL
SELECT *
FROM movies
ORDER BY year
```


By default the ORDER BY command sorts the data in ascending order. This means that the records in the results table will be ordered from smallest to largest year.

```SQL
SELECT *
FROM movies
ORDER BY year
```

Your extracted data will be sorted in ascending order by default. If you need the data sorted in descending order (from largest to smallest) you need to add the DESC keyword. 

Complete the query to sort data in descending order

```SQL
SELECT *
FROM customers
ORDER BY age DESC
```

By default, data is sorted in ascending order. You can use the explicit ASC keyword to clarify and make your queries more readable, particularly when writing complex queries.

Complete the query and make it explicit for the reader that the result table will be sorted in ascending order

```SQL
SELECT *
FROM customers
ORDER BY age ASC
```


You can also sort data by a field that contains text. The default ascending order for text is alphabetical order.

Match the order with the keyword

ant, cat, dog: ASC
dog, cat, ant: DESC


⭐ You can sort extracted data with the ORDER BY command

⭐ DESC sorts data in descending order (from largest to smallest, or Z to A)

⭐ ASC sorts data in ascending order (from smallest to largest, or A to Z)



## Limiting Data:

The LIMIT keyword extracts a limited number of records.

Complete the SQL query to extract the first 10 records

```SQL
SELECT *
FROM employees
LIMIT 10
```


LIMIT is usually combined with ORDER BY to extract the records that rank the highest/lowest.

Complete to select the 10 most expensive products

```SQL
SELECT *
FROM products
ORDER BY price DESC
LIMIT 10
```


LIMIT is applied as the last operation. The results will be sorted first, then limited.

What will this query extract?

```SQL
SELECT *
FROM products
ORDER BY price ASC
LIMIT 5
```

It will extract the 5 records with the lowest prices


![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/eca33d2c-1787-4836-9b4c-5ccad4442f9d)

The OFFSET parameter is used with LIMIT to skip a number of records. 

Change the OFFSET number to see the effect on the results table

```SQL
SELECT title
FROM movies
LIMIT 3 OFFSET 2
```

OFFSET 2 will skip the first 2 rows
and start extracting from the 3rd record



⭐ LIMIT is used to reduce the number of records in a results table

⭐ OFFSET skips a number of records

⭐ ORDER BY can be combined with LIMIT and OFFSET



## Data Types:

A data table is filled with values. There are different types of values.

Text values and Numeric Values.


![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/913950cb-b8c8-4f96-a11c-8416005d90ef)

When data comes in the form of numbers you can do calculations with the values.

You can include calculations in the results table

```SQL
SELECT name, price+delivery AS TOTAL
FROM sales
```

You can give columns a temporary name (or alias) using the AS keyword
 
Run the query and look at the results table header

```SQL
SELECT name, price*delivery AS multiplication
FROM sales
```

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/9132ca56-e49e-45e0-a6d6-3046996b2a5b)

A piece of text data is technically called a string. An operation that you can do with strings is concatenation.


Concatenation joins strings together. Run the code to see the results table.

```SQL
SELECT CONCAT(first_name, last_name)
FROM employees
```

⭐ Values can have different data types

⭐ String is the data type for text values

⭐ You can do calculations with the values in numerical fields




### Tennis Tournament

You are organizing a tennis tournament with multiple matches. Each match consists of three sets, and players earn scores in each set.

You have the following matches table:

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/3febe657-45da-44ef-a41b-ce4624ce9dfc)

Write a query to select the players' names and the total points as a field called Total.

My answer:

```SQL
-- select players` names and the total points as Total
SELECT player_name, set_1+set_2+set_3 AS Total 
FROM matches
```



## Filtering Data

**WHERE** is used to extract records that meet a condition.

Complete the query to extract the studio records with name='Walt Disney'

```SQL
SELECT *
FROM studio
name = 'Walt Disney'
```


When referring to string values in SQL code, you need to use single quotation marks around the text.

```SQL
SELECT *
FROM studio
WHERE name = 'Walt Disney'
```


![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/311396a4-42e8-4866-a768-b2e87081660b)

You can also create conditions for filtering with numerical values. The highlighted records meet a condition. This condition is…

year > 2000


You can use comparison operations to access data that meets a condition.

```SQL
5 < 9
```

A comparison operation always results in one of these two outcomes: Yes (True) or No (False)

```SQL
50 > 100
```

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/be3f9d67-3a9f-4b0c-8557-796eec0fc180)

Which movies meets the condition year > 2010 (after 2010)

Frozen

```SQL
SELECT title
FROM movies
WHERE year > 2000
```

This query extracts… Movies after 2000


The condition we use to filter records comes after WHERE. Only records that make the condition True will be extracted

Complete the query

```SQL
SELECT title
FROM movies
WHERE year < 1990
```

Complete the query to filter the songs that are longer than 3 minutes

```SQL
SELECT *
FROM songs
WHERE length > 3
```

Filter the books that were published in 2023

```SQL
SELECT titles
FROM books
WHERE year = 2023
```

Filter the books in the novel category

```SQL
SELECT title
FROM books
WHERE category = 'novel'
```

⭐ WHERE is used to filter data based on specific conditions

⭐ Comparison operations are needed to create different conditions

⭐ String values in SQL code need to be surrounded by quotes.



## Online Bookstore

You are working as a data analyst for an online bookstore.

You have the following table called books

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/fd9aa0cb-b7a5-4203-9995-4ada8dfa459b)

Write a query to select all fields from the books table, but only retrieve the books that belong to the 'Fiction' genre.

```SQL
-- select all fields, filter by genre 'Fiction'
SELECT *
FROM books
WHERE genre = 'Fiction'
```


## Pattern Matching

The LIKE keyword is used with the WHERE command to search for patterns in string values.

Complete the query to extract all the Avengers comics

```SQL
SELECT *
FROM comics
WHERE title LIKE 'The Avengers%'
```

The % symbol can replace any number of characters (one, multiple or none) in a string to create patterns.

```SQL
SELECT title
FROM comics
WHERE title LIKE 'The Avengers%'
```

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/8fa6520e-2e14-41a6-8033-22adaf82449f)


The % special symbol is known as a wildcard and is used to create patterns. 

You can use patterns to extract email addresses that share the same domain.

Select the string that matches the pattern '%gmail.com'

r.simpsons@mail.com
r.simpsons@gmail.us
r.simpsons@gmail.com - **Dette er det rigtige svar**


LIKE is used to filter strings, so you must enclose the pattern in **single quotes ' '**.

```SQL
SELECT email
FROM users
WHERE email LIKE '%gmail.com'
```

The % wildcard can be used in any part of the pattern and as many times as needed.

Extract all the titles that contain the word Avengers

```SQL
SELECT *
FROM comics
WHERE title LIKE '%Avengers%'
```

Patterns with the LIKE operator are case-sensitive in most database systems. This means that the pattern will treat uppercase and lowercase characters as different.

```SQL
SELECT *
FROM comics
WHERE title LIKE 'the Avengers%' --Because it's case-sensitive, it will only work with a big T (The Avengers)
```


The % symbol stands for any number of characters, including zero characters.

Which pattern matches both 'service fee' and 'fee refund' values?

'fee%'

'%fee%' - This is the correct answer

'%fee'


LIKE is used to find patterns in… string fields


When numbers are part of a string they can also be matched with patterns.

Which record will be extracted by the query?

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/6189035d-b264-4d91-9e38-b85472319667)

```SQL
SELECT *
FROM comics
WHERE title LIKE 'Spider-Man 2%'
```

2nd
1st - **This is the correct answer**


Which strings will match the pattern 'Package%1%'?

Select all correct answers.

Package 10E: Business Plan - **This one is the correct answer**

Package 25A: Economy Plan

Package AD1: Intermediate Plan - **And this one is the correct answer**


⭐ LIKE is used to search for patterns in string fields

⭐ LIKE patterns are case-sensitive

⭐ When a string field contains numbers, they are treated as characters


## Chocolate!

A restaurant is creating a new dessert menu and wants to identify desserts with names that include the word 'chocolate'. You are given the following desserts table:

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/eb88acaa-a8c3-499e-85bd-d92dfdd3e8b6)

Write a query to select the dessert name and price from the desserts table where the dessert name contains the word 'chocolate'.

```SQL
/*
select the dessert name and price
where the name contains 'chocolate'
*/
SELECT name, price
FROM desserts
WHERE name LIKE 'chocolate%'
```


## Advanced Pattern Matching

The **underscore symbol _** is another wildcard and represents 1 single character only.

Which product code matches the pattern **'A_B8'**?

A8B5

A15B8

AB8

A4B8 - **This is the correct answer**


You can include multiple queries in your SQL code. You just need to separate them with a semicolon(;)

```SQL
SELECT name, code
FROM products;

SELECT name
FROM products
WHERE code LIKE 'A_B_';
```

Patterns are case-sensitive. 

LOWER() and UPPER() commands are used to convert strings to lower or uppercase.

```SQL
SELECT LOWER(title)
FROM movies;
SELECT UPPER(title)
FROM movies;
```

Use LOWER (or UPPER) with LIKE in the WHERE command line for case-insensitive pattern matching

```SQL
SELECT title
FROM books
WHERE LOWER(title) LIKE '%cooking%'
```

The query performs a case-insensitive pattern search and produces a results table with book titles…

unchanged - **This is the correct answer**
in lowercase


You can use both UPPER() and LOWER() operations for case-insensitive pattern matching.

The characters in your pattern then just need to match your operation.

```SQL
SELECT name
FROM employees
WHERE UPPER(name) LIKE 'DAN%'
```

Complete the query to perform a case-insensitive pattern search

```SQL
SELECT title
FROM books
WHERE LOWER(title) LIKE '%robots%'
```

⭐ the underscore _ wildcard represents any single character in a pattern

⭐ You can use UPPER() and LOWER() commands to perform case-insensitive pattern searches.



## SQL Conditions

You can use conditions to write more precise queries and extract only the data you need.

You are already familiar with the >, < and = comparison operators.

 

There are more comparison operators you can use to make your queries more precise.

greater than or equal to **>=**

less than or equal to **<=**

not equal to **<>**


When running a filtering query. Only those records that make the condition true will be extracted.

The code below will result in 2 tables. The first one helps us to see which records meet the condition. The second one is the result of the filtering query.

```SQL
SELECT year, year > 2000 AS result
FROM movies;
```

The not equal operator <> can be used with both numbers and string values.

![image](https://github.com/Darhaq/H2Maalpinde/assets/116630093/0492909f-4fec-4260-88da-44caf47e7338)

```SQL
/*The semicolon isn't required for single queries, but it's a good practice to use 
 semicolons for clarity, consistency and readability*/
SELECT *
FROM songs
WHERE category <> 'Jazz';
```