
✅ Detailed Explanation of Task 2: Data Insertion and Handling NULLs


---

1️⃣ INSERT INTO → Adding Data to Tables

➤ Purpose:

To add new records (rows) into database tables.

You can insert all column values or leave some as NULL (unknown/missing).


➤ Example Explanation:

INSERT INTO Customers (Name, Email, Phone, Address) 
VALUES 
('John Doe', 'john@example.com', '9876543210', '123 Main St'),
('Alice Smith', 'alice@example.com', NULL, '456 Park Ave'), -- NULL phone
('Bob Brown', 'bob@example.com', '9123456789', NULL); -- NULL address

John Doe has complete information.

Alice Smith has no phone number → NULL.

Bob Brown has no address → NULL.


➡ NULL means data is missing but acceptable as per table design.


---

2️⃣ Handling NULL values

➤ Why NULL is important:

In real applications, not all data is available immediately.

NULL allows you to insert records with missing optional information.

Later, you can fill these NULLs using UPDATE.


➤ Example:

INSERT INTO Products (ProductName, Price, Stock) 
VALUES 
('Rice Bag 10kg', 800.00, NULL); -- Stock is NULL

Here, Stock is unknown for now.

NULL acts as a placeholder for missing data.



---

3️⃣ UPDATE → Modifying Existing Data

➤ Purpose:

Used to update existing data in tables.

You must use a WHERE condition to specify which record to update.


➤ Example Explanation:

UPDATE Products 
SET Stock = 100 
WHERE ProductID = 3; -- Updates Rice Bag stock

Initially, Stock was NULL for ProductID=3.

This query updates Stock to 100.


Another example:

UPDATE Customers 
SET Address = '789 Lake View' 
WHERE CustomerID = 3; -- Updates Bob Brown's address

Bob’s address was NULL.

This query updates it with the correct address.


➡ Good Practice: Always use WHERE with UPDATE to avoid changing all rows accidentally.


---

4️⃣ DELETE → Removing Data from Tables

➤ Purpose:

To remove unnecessary or incorrect records from tables.

Use WHERE to delete specific records only.


➤ Example Explanation:

DELETE FROM Customers 
WHERE CustomerID = 2; -- Deletes Alice Smith

Removes Alice’s record completely from Customers table.


Another example:

DELETE FROM ProductCategory 
WHERE ProductID = 2 AND CategoryID = 2; -- Removes T-Shirt from Fashion category

Deletes the link between Product (T-Shirt) and Category (Fashion).

The product remains, only its category mapping is deleted.


➡ Important: Always use WHERE with DELETE to avoid deleting entire tables.


---

✅ Final Outcome:

Task	What Happened?

INSERT	Added data with some missing values (NULLs)
UPDATE	Filled missing data & corrected info
DELETE	Removed specific unwanted records
Result	Clean, consistent, well-populated E-commerce database


---

✅ Visual View of this process:

Step	Action Example	Affects Table

INSERT	Add Customers, Products, Orders	Adds new rows
NULL Handling	Allow missing Phone/Stock while insert	Keeps flexibility
UPDATE	Fill NULLs or correct mistakes	Updates existing
DELETE	Remove unwanted records with conditions	Cleans database
