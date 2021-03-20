Tags help define multiple entities within the app. Transaction splits can be tagged, budgets can be auto calculated from tag presets, transaction line items can be tagged. Tags are also scoped on a PER USER basis. Meaning that a user's tags are the only tags that auto complete. They can create whatever tags they want, but since the name can give away details, we don't want users to figure out other user's tags.

A user will be able to manage their tags within their settings. This allows them to change the name & color to fit their use case.

## 🏗 Database Schema
*Table Name:* tags

* id bigint(20) auto_increment - Primary Key auto increments
* user_id bigint(20) - ID of the user the tag belongs to.
* name string - The name of the tag
* color string - The color of the tag
* created_at timestamp - Date the tag was created
* updated_at timestamp - Date the tag was updated

## 🔗 Relationships
* A Tag Belongs To Many Transaction Splits
* A Tag Belongs To Man Transactions

## 🖥 Model
App/Models/Tags/Tag.php

## 💭 Future Ideas

### Manage Tag Colors in Settings
By default tag colors get generated automatically. Sometimes these may not make too much sense. We should allow the user to edit their tag colors in the admin. For example, maybe a tag gets generated as red. This should be an alert, not something that is not so alerting.