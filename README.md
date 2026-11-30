# 4a-isi-projet-back
Database de l'application Pol-eat-heck.

## Collaborateurs
- RRado3
- esirem-chassel

## Autres dépôts
- Back: https://github.com/RRado3/4a-isi-projet-back
- Front : https://github.com/rrado3/4a-isi-projet-front

```mermaid
erDiagram
    USER ||--o{ ORDERS : passe
    ORDERS ||--|{ ORDERITEM : contient
    PRODUCT ||--o{ ORDERITEM : "est commandé"
    MENU ||--o{ ORDERITEM : "est commandé"
    MENU ||--o{ MENUPRODUCT : contient
    PRODUCT ||--o{ MENUPRODUCT : "est dans"
```