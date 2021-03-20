Transactions are individual payments or incomes that are recorded. They are essentially actions that occur on an account. Transactions have the ability to be budgeted, tagged, split and calculated.

## 🏗 Database Schema
*Table Name:* transactions

* id bigint(20) auto_increment - Primary Key auto increments
* unique_id varchar(255) - Unique generated key for the transation
* user_id bigint(20) - ID of the user the transaction belongs to. 	
* accountable_id bigint(20) - ID of the account the transaction belongs to
* accountable_type varchar(255) - The class name of the account the transaction belongs to. 
* amount decimal(10,2) - The amount of the transaction
* date date - The date the transaction took place
* name varchar(255) - Name of the transaction
* description text - Description of the transaction
* direction varchar(255) - Determines whether the transaction was expense or income.
* reconciled int(11) - Was the transaction reconciled
* created_at timestamp - Date the transaction was created
* updated_at timestamp - Date the transaction was updated

## 🔗 Relationships
* A Transaction Has Many Line Items
* A Transaction Has Many Tags Through Line Items
* A Transaction Has Many Splits
* A Transaction Has Many Tags
* A Transaction Belongs To A User
* A Transaction Polymorphically Belongs To An Account

## 📝 Notes
* A Transaction's tags are only used if the transaction HAS NOT been split. When a transaction has been split, the split's tags are used.

## 💭 Future Ideas

### Upon Import, Attempt to Map Duplicate Transactions
How would this work? You'd upload your import file containing all of your transactions. You'd then get the earliest and latest date of the transactions in the file from the database. 

*Example:* My file has dates from 02-01-2021 - 02-28-2021. I'd grab all transactions in the database from 02-01-2021 - 02-28-2021 for the user. 

Once I have the transactions, I'd match based on a combination of date + amount and then flag the transaction on the import screen as a possible duplicate. Using this method, it will prevent users from uploading duplicate transactions. We will also load a limited amount of transactions to avoid speed pitfalls and memory failures.

### Allow Transactions to be Set to a Budget Item Regardless of Date
This will come into play more when we start allocating budgets. However, we will need to apply forward budgeting and backward budgeting if necessary. 

*Example:* Your paycheck comes in late and you have to pay rent twice in one month. You should be able to allocate the two months accordingly.

### Transfer Transaction Status
Having multiple financial accounts, you will most likely transfer money between accounts. This shouldn't be an expense on one and income on another. It's literally a lateral move.

*Example:* You pay your Chase Credit Card from your US Bank Checking account. The bill is $429.58. The -$429.58 from your US Bank Checking should not be an expense and the +$429.58 to your Chase Credit Card should not be income. They should both be flagged as a transfer and not count towards any income or expense. The expenses on the credit card bill will be the expenses.

### Set Up Transaction CSV Mapping per Institution
Each financial institution will have it's own mapping for how their CSV exports. We should be able to globally control this for users who still want to upload CSVs from the institution. We could save mapping with default institutions and make a README file for all of their information. This is lower on the priority list since we will be implementing Plaid to do the importing automatically.