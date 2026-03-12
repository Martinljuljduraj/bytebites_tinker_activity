classDiagram
    class Customer {
        +name: String
        +purchaseHistory: List~Transaction~
    }
    
    class Item {
        +name: String
        +price: float
        +category: String
        +popularityRating: int
    }
    
    class Collection {
        +items: List~Item~
        +filterByCategory(category: String): List~Item~
    }
    
    class Transaction {
        +customer: Customer
        +items: List~Item~
        +totalCost: float
        +computeTotal(): float
    }
    
    Customer ||--o{ Transaction : purchaseHistory
    Transaction ||--o{ Item : selectedItems
    Collection ||--o{ Item : allItems
    Customer --> Collection : browses