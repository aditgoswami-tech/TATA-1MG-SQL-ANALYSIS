# Database Schema Notes

The SQL script references these tables and fields. This document records only the tables/columns visible in the submitted queries; it is not a full database schema.

| Table | Fields referenced |
|---|---|
| `ORDERS` | `ORDER_ID`, `ORDER_STATUS`, `ORDER_VALUE`, `ORDER_DATETIME`, `DELIVERED_DATETIME`, `DELIVERY_TYPE`, `CUSTOMER_ID` |
| `CUSTOMERS` | `CUSTOMER_ID`, `CITY_ID` |
| `CITIES` | `CITY_ID`, `CITY_NAME`, `REGION` |
| `ORDER_ITEMS` | `ORDER_ID`, `PRODUCT_ID`, `QUANTITY`, `UNIT_PRICE`, `ITEM_STATUS`, `SUBSTITUTED_FROM_PRODUCT_ID` |
| `PRODUCTS` | `PRODUCT_ID`, `CATEGORY`, `SELLING_PRICE` |

## Relationships used
- `CITIES.CITY_ID` joins to `CUSTOMERS.CITY_ID`.
- `CUSTOMERS.CUSTOMER_ID` joins to `ORDERS.CUSTOMER_ID`.
- `ORDERS.ORDER_ID` joins to `ORDER_ITEMS.ORDER_ID`.
- `ORDER_ITEMS.PRODUCT_ID` joins to `PRODUCTS.PRODUCT_ID`.
- `ORDER_ITEMS.SUBSTITUTED_FROM_PRODUCT_ID` joins to `PRODUCTS.PRODUCT_ID` as the original product.

Confirm the actual primary keys, foreign keys, data types, and nullability in MySQL Workbench before making schema-level assumptions.
