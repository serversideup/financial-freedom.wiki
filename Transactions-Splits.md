Transactions can be split into multiple parts. The reason for this is not every transaction is a 1-to-1 relationship to a budget item. For example, if you go to a department store and get necessities, but also some fun items, this should be able to be split conveniently.

The splits are what we are going to allow to budget. Essentially you can dive further into your transactions by applying line items to a transaction (like a receipt). Line items can also be saved to a split. However, we are applying transaction splits to certain budgets because the majority of users want this to be as easily done as possible and not everyone will record every line item. If you bought 100 items, recording them all, could be a pain. If you want to, by all means, but splitting it by amount is the most common scenario.

## 🏗 Database Schema
*Table Name:* transactions_splits

* id bigint(20) auto_increment - Primary Key auto increments
* transaction_id bigint(20) - ID of the parent transaction we are splitting
* amount decimal(10,2) - The amount of the split on the transaction
* name string - The name of the split
* description text - A description of the split
* created_at timestamp - When the split was created
* updated_at timestamp - When the split was updated

## 🔗 Relationships
* A Transaction Split Belongs To A Transaction
* A Transaction Split Has Many Line Items
* A Transaction Split Belongs To Many Tags


## 🖥 Model
App/Models/Transactions/Split.php

## 📝 Notes
* The sum of the splits can not be greater than the amount of the parent transaction.
* The sum of the splits can be less than the amount of the parent transaction. If this is the case, the parent transaction will equal the original amount of the transaction - the sum of the splits. This allows you to split the original transaction multiple times.
* We can only split a transaction that is outflow, meaning money is spent. Budgeting is how you'd split an inflow amount of money, money into your account.
* A split's tags are used instead of a transaction's tags if the transaction is split.

## 💭 Future Ideas

### Edit Transaction Splits
We should allow for editing of transaction splits so we can retag, name, adjust amount, etc.