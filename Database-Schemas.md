> [!IMPORTANT]
> 02/28/2026 - This page will soon be removed. Documentation for database tables will be provided at a repository level.

Quantum Mart utilizes PostgreSQL for its database. The schema for each table is listed here.

# cart_items
### 🔧 Purpose
- Stores items users have added to their carts.

### 📄 Table Schema
<details>
<summary>Show Schema</summary>

| Column Name | Datatype | Nullable | Default | Description |
| ----------- | -------- | -------- | ------- | ----------- |
| user_id | FK `UUID` | No | | The ID of the user this cart item belongs to. |
| listing_id | FK `UUID` | No | | The ID of the listing this cart item is for. |
| quantity | `INT` | No | 1 | Amount of this item which is in the cart. |
| cart_item_id | PK `UUID` | No | `gen_random_uuid()` | Unique identifier for this cart item. |
</details>

### 🔒 Constraints
- Quantity must be above 0.
- Cart items will get deleted if the listing or user is deleted.

# item_listings
### 🔧 Purpose
- Stores information related to items presently being sold by users.
- Listings will never get hard-deleted. This is to preserve financial records.

### 📄 Table Schema
<details>
<summary><b>Show Schema</b></summary>

| Column Name | Datatype | Nullable | Default | Description |
| ----------- | -------- | -------- | ------- | ----------- |
| seller_id | FK `UUID` | No | | User ID of user selling the item. |
| title | `VARCHAR(200)` | No | | Name of the listing. |
| description | `TEXT` | Yes | | Description of the listing. |
| price | `NUMERIC(10,2)` | No | | How much the item costs. |
| image_url | `TEXT` | Yes | | Image URL of the product. |
| created_at | `TIMESTAMP` | No | `now()` | When the listing was created. |
| updated_at | `TIMESTAMP` | No | `now()` | When the listing was last updated. |
| id | PK `UUID` | No | `gen_random_uuid()` | Unique ID for the listing. |
</details>

### 🔒 Constraints
- Price must be non-negative.
- Listing is deleted when user holding the seller ID is deleted. (This needs to be addressed)

# order_items
### 🔧 Purpose
- Holds information for every individual item bought in an order.

### 📄 Table Schema
<details>
<summary><b>Show Schema</b></summary>

| Column Name | Datatype | Nullable | Default | Description |
| ----------- | -------- | -------- | ------- | ----------- |
| order_item_id | PK `UUID` | No | `gen_random_uuid()` | Identifier for the order item. |
| order_id | FK `UUID` | No | | ID of the original order this item is a part of. |
| listing_id | FK `UUID` | No | | ID of the listing this item originates from. |
| seller_id | FK `UUID` | No | | User ID of the original seller. |
| quantity | `INT` | No | | Amount of this item in the order. |
| price_each | `NUMERIC(10,2)` | No | | The original price this item was bought at. |
| status | `VARCHAR(50)` | No | PAID_PENDING_SHIPMENT | The status on the item. |
| paid_at | `TIMESTAMP` | No | `now()` | When the payment was made for the item. |
</details>

### 🔒 Constraints
- price_each must be a positive number.
- Quantity must be greater than 0.
- Status must be one of the following:
    - PAID_PENDING_SHIPMENT
    - SHIPPED
    - COMPLETED
    - CANCELLED
    - REFUNDED

# orders
### 🔧 Purpose
- Represents a group of purchased items made by a user.

### 📄 Table Schema
<details>
<summary><b>Show Schema</b></summary>

| Column Name | Datatype | Nullable | Default | Description |
| ----------- | -------- | -------- | ------- | ----------- |
| buyer_id | FK `UUID` | No | | User ID of the user who made the order. |
| order_id | PK `UUID` | No | `gen_random_uuid()` | Identifier for the order. |
| status | `VARCHAR(50)` | No | pending | Status of the order. |
| total_paid | `NUMERIC(10,2)` | No | | How much the buyer paid in total. |
| created_at | `TIMESTAMP` | No | `now()` | When the order was made. |
| shipping_firstname | `VARCHAR(100)` | No | | First Name of the buyer. |
| shipping_lastname | `VARCHAR(100)` | No | | Last Name of the buyer. |
| shipping_address1 | `VARCHAR(150)` | No | | Shipping address details: Street, number, etc. |
| shipping_address2 | `VARCHAR(50)` | Yes | `null` | Second part of the address, such as Apt 2. |
| shipping_city | `VARCHAR(100)` | No | | City to ship the items to. |
| shipping_state | `VARCHAR(50)` | No | | U.S. State to ship the items to. |
| shipping_zip | `VARCHAR(10)` | No | | ZIP code of the shipment. |
| shipping_phone | `VARCHAR(20)` | No | | Phone number associated with the order. |
</details>

### 🔒 Constraints
- Status must be one of the following:
    - pending
    - completed
- Total paid must be a positive number.

# users
### 🔧 Purpose
- Holds information on registered users.

### 📄 Table Schema
<details>
<summary><b>Show Schema</b></summary>

| Column Name | Datatype | Nullable | Default | Description |
| ----------- | -------- | -------- | ------- | ----------- |
| username | `VARCHAR(50)` | No | | Text identifier for the user. |
| password_hash | `VARCHAR(255)` | No | | The user's hashed password. |
| email | `VARCHAR(255)` | Yes | | Email associated with this user. |
| id | PK `UUID` | No | `gen_random_uuid()` | Primary identifier for this user. |
| coin_balance | `NUMERIC(12,2)` | No | 1000.00 | Amount of currency this user has. |
| role | `VARCHAR(50)` | No | user | Level of privilege this user has. |
| created_at | `TIMESTAMP` | No | `now()` | When this user was created. |
</details>

### 🔒 Constraints
- User role is one of the following:
    - user
    - moderator
    - admin
    - superadmin
- Username is unique.
- Username abides by this Regular Expression: `^[A-Za-z0-9_-]+$`
    - Allows either capital or lowercase letters.
    - Allows numbers.
    - Allows dashes or underscores.
