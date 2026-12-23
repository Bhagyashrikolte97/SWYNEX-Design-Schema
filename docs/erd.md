# ERD — SWYNEX Task 01

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    PRODUCTS  ||--o{ ORDERS : appears_in

    CUSTOMERS {
        TEXT customer_id PK
    }
    PRODUCTS {
        TEXT product_id PK
    }
    ORDERS {
        TEXT order_id PK
        TEXT customer_id FK
        TEXT product_id FK
        INTEGER quantity
        NUMERIC price
        TEXT status
    }
```

Each order row references one customer and one product. A customer or product may be referenced by multiple orders. This matches the supplied six-column input, which has one product per order row.
