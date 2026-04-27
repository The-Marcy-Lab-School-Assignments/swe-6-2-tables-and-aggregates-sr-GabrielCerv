# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1
What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

--- A data type is a stored value that is assigned to tell the database what value the data will represent. This matters a lot because the incoming data has to be validated,manage storage for incoming data, and decide what operations can be performed on the column.  
For example if you are storing ingredients in a table the data type would most likely be a TEXT data type, so if you you had put a INT value instead it would not be able to read the data type because it reads a INT value when the data value is really a TEXT value like "garlic". 

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

--- A constraint is a assignment/rule that guards what data can be entered, assisting with maintaining consistency and accuracy in each column. Two common constraints are NOT NULL and UNIQUE. NOT NULL sets a rule that the column value cannot be left empty or else it could cause data input issues. UNIQUE sets a rule that says every value in that column has to be different ensuring that there are no repeating values that could cause colliding input issues.

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

--- `WHERE` and `HAVING` are both used to filter your data in a query, yet they target different points of the process.
`WHERE` is attempting to retrieve raw data from a specific row of choice with a set of conditions. `WHERE` happens before the grouping. `HAVING` uses results from aggregated query, so that it has to comes after using GROUP BY so it shows grouped results. 


## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

--- A seed file is a original starting point for all developers working on a project. Seeding a file is used to ensure that all people working on the application has matching starting data. Without seeding every single person would have to manually create their data which would lead to a variety of error/differences in values that creates an impossible workspace. A seed file has predefined records to build the framework for you table of data, assisting with testing features and working on bugs. 

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
-- SELECT customer_name, SUM(total) AS total_spending FROM orders GROUP BY customer_name HAVING SUM(total) > $100;

```
