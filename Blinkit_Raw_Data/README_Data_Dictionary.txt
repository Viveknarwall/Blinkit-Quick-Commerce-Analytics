# Blinkit – Quick Commerce Sales & Business Performance Analytics
## Raw synthetic dataset package

IMPORTANT: This is fictional, synthetic practice data. It is NOT actual Blinkit data and is not sourced from Blinkit's systems.

## Files
- Orders.csv: One row per order. Order/customer/store/partner references, order status, timestamps, order-level amounts, delivery duration and channel.
- Order_Items.csv: One row per product line within an order. Contains order and product references, quantity, selling price, discount percentage and line status.
- Customers.csv: Customer profile and segmentation attributes. Customer names are varied, fictional Indian-style full names.
- Products.csv: Product catalog with brand, category, sub-category, MRP, unit cost and perishability.
- Stores.csv: Dark store / micro-fulfilment centre master data and geography, with fictional manager names.
- Delivery_Partners.csv: Delivery partner master data and vehicle information, with fictional human-readable names.
- Payments.csv: Payment transaction export, one payment record per order in this sample.
- Inventory.csv: Store-product stock snapshots with opening, received, sold and closing quantities.
- Targets.csv: Monthly sales and order targets by store.

## Approximate row counts
- Orders: 50,000
- Order_Items: 100,000+
- Customers: 15,000
- Products: 504
- Stores: 50
- Delivery_Partners: 300
- Payments: 50,000
- Inventory: 20,000
- Targets: 600

## Key relationships (for reference only; no model is provided)
- Orders.customer_id -> Customers.customer_id
- Orders.store_id -> Stores.store_id
- Orders.partner_id -> Delivery_Partners.partner_id (blank for some cancelled orders)
- Order_Items.order_id -> Orders.order_id
- Order_Items.product_id -> Products.product_id
- Payments.order_id -> Orders.order_id
- Inventory.store_id -> Stores.store_id
- Inventory.product_id -> Products.product_id
- Targets.store_id -> Stores.store_id

## Data quality practice
Some descriptive columns contain blanks, inconsistent casing/leading or trailing spaces, and a small number of mixed date representations. A few amount values contain an INR currency symbol and thousands separators as text. These are intentional Power Query cleaning exercises. Key columns are kept consistent to preserve relationships.

## Suggested project period
Calendar year 2025. Build your own Date table, clean the raw exports, decide the fact/dimension structure, create relationships, write DAX measures and build the report.
