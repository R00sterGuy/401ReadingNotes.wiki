# SQL Injection, What can you do?
We need to understand SQL injection as best as we can seeing that it is SQL is the dominant method of inserting, filtering and retrieving info from a database
1. What is SQL injection?
The manipulation of an applications SQL queries by inserting SQL code into user input fields
2. Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
If the login section of a web site is vulnerable to SQL injection then one could use the command “ ‘ OR ‘1’=’1 to gain access, this is because that code always evaluates to true.
3. What are some ways to prevent SQL injection attacks on a web server?
* Separate the SQL queries from the user input through the use of parameterized queries. 
* Sanitize user input fields to ensure the adhere to expected formats, reject input that doesn’t meet the defined criteria
* Implement web application firewalls (WAFs)
## Things I wanna know more?
What can you do with SQL? SQL commands can be used to Create, Read, Update and Delete info inside of a table


