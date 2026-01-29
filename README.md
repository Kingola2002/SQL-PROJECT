# SQL-PROJECT
SQLQUery1 shows the full dataset

Q3. Displays in descending order of seniority the male employees whose net salary (salary + commission) is greater than or equal to 8000. 
The resulting table includes the following columns: Employee Number, First Name and Last Name, Age, and Seniority.

-Q4. Displays products that meet the following criteria: (C1) quantity is packaged in bottle(s),
(C2) the third character in the product name is 't' or 'T', (C3) supplied by suppliers 1, 2, or 3,
(C4) unit price ranges between 70 and 200, and (C5) units ordered are specified (not null). 
The resulting table includes the following columns: product number, product name, supplier number, units ordered, and unit price.

Q5 Displays customers who reside in the same region as supplier 1, meaning they share the same country, city, and the last three digits of the 
postal code. The query should utilize a single subquery. The resulting table includes all columns from the customer table.

Q6. For each order number between 10998 and 11003, it does the following:  
Display the new discount rate, which should be 0% if the total order amount before discount (unit price * quantity) is between 0 and 2000, 
5% if between 2001 and 10000, 10% if between 10001 and 40000, 15% if between 40001 and 80000, and 20% otherwise.
Display the message "apply old discount rate" if the order number is between 10000 and 10999, 
and "apply new discount rate" otherwise. The resulting table displays the columns: order number, new discount rate, 
and discount rate application note.

Q7. Displays suppliers of beverage products. The resulting table displays the columns:
supplier number, company, address, and phone number.

Q8. Displays customers from Berlin who have ordered at most 1 (0 or 1) dessert product. 
The resulting table displays the column: customer code

Q9. Displays customers who reside in France and the total amount of orders they placed every Monday in April 1998 
(considering customers who haven't placed any orders yet). The resulting table displays the columns: customer number, 
company name, phone number, total amount, and country.

Q10. Displays customers who have ordered all products. 
The resulting table displays the columns: customer code, company name, and telephone number.

Q11. Displays for each customer from France the number of orders they have placed. 
The resulting table displays the columns: customer code and number of orders.

Q12. Displays the number of orders placed in 1996, the number of orders placed in 1997, and the difference between these two numbers. 
The resulting table displays the columns: orders in 1996, orders in 1997, and Difference.
