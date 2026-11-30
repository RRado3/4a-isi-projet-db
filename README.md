# 4a-isi-projet-back
Database de l'application Pol-eat-heck.
```mermaid
classDiagram
    direction LR

    class USER {
        INTEGER id PK
        TEXT username UK
        TEXT password
        BOOLEAN is_admin
        BOOLEAN is_blocked
    }

    class PRODUCT {
        INTEGER id PK
        TEXT name
        INTEGER price
        INTEGER stock
        BOOLEAN is_available
    }

    class MENU {
        INTEGER id PK
        TEXT name
        INTEGER price
        DATE start_date
        DATE end_date
    }

    class MENUPRODUCT {
        INTEGER menu_id PK, FK
        INTEGER product_id PK, FK
    }

    class ORDERS {
        INTEGER id PK
        INTEGER user_id FK
        DATE pickup_date
        BOOLEAN picked_up
    }

    class ORDERITEM {
        INTEGER id PK
        INTEGER order_id FK
        INTEGER product_id FK
        INTEGER menu_id FK
        INTEGER quantity
    }

    class CLOSURE {
        INTEGER id PK
        DATE day UK
    }

    USER "1" -- "0..*" ORDERS
    ORDERS "1" -- "0..*" ORDERITEM
    PRODUCT "1" -- "0..*" ORDERITEM
    PRODUCT "1" -- "0..*" MENUPRODUCT
    MENUPRODUCT "0..*" -- "1" MENU
    ORDERITEM "0..*" -- "1" MENU
```

## Collaborateurs
- RRado3
- esirem-chassel

## Autres dépôts
- Back: https://github.com/RRado3/4a-isi-projet-back
- Front : https://github.com/rrado3/4a-isi-projet-front

