Line items are individual items purchased on a transaction. They give a visual of what each transaction entailed so the user can take detailed notes on what they bought.

These would be items on a receipt, invoice, etc. that you can divide up that make up your transaction. When splitting on line items for budgets it helps you identify where your money is going.

## 🏗 Database Schema
*Table Name:* transactions_line_items

* id bigint(20) auto_increment - Primary Key auto increments
* transaction_id bigint(20) - References original transaction id
* amount decimal(10,2) - Amount of the individual line item
* description text - Any notes, name, etc of the line item
* created_at timestamp - The date the line item was created
* updated_at timestamp - The date the line item was updated

## 🔗 Relationships
* A Line Item belongs to a Transaction