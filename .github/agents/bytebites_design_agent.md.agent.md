---
name: ByteBites Design Agent
description: A focused agent for generating and refining ByteBites UML diagrams and scaffolds.
tools: ["read", "edit", "agent"]

# tools: ['vscode', 'execute', 'read', 'agent', 'edit', 'search', 'web', 'todo'] # specify the tools this agent can use. If not set, all enabled tools are allowed.
---

<!-- Tip: Use /create-agent in chat to generate content with agent assistance -->

Define what this custom agent does, including its behavior, capabilities, and any specific instructions for its operation.

This agent is designed to assist in the design and implementation of the ByteBites application. It will generate UML diagrams based on the provided specifications and refine them iteratively. The agent can read specifications, edit diagrams, and use other agents to execute tasks as needed. It will focus on creating clear and accurate representations of the system's architecture, ensuring that all components are well-defined and interconnected according to the client's requirements.

## Revised UML Class Diagram for ByteBites

Based on the candidate classes (Customer, Item, Collection, Transaction) and the system requirements, here's a refined UML class diagram. This version includes more detailed attributes, methods, and clarifies the relationships:

### Explanation of Relationships
- **Customer** has a one-to-many relationship with **Transaction** (purchaseHistory), as customers can have multiple past transactions.
- **Transaction** has a many-to-many relationship with **Item** (selectedItems), since multiple items can be selected in one transaction, and items can appear in multiple transactions.
- **Collection** has a one-to-many relationship with **Item** (allItems), representing the full catalog of available items.
- **Customer** associates with **Collection** (browses), indicating customers interact with the collection to select items.

### Mermaid.js Code for the Diagram
```
classDiagram
    class Customer {
        +name: String
        +purchaseHistory: List~Transaction~
        +verifyUser(): boolean
    }
    
    class Item {
        +name: String
        +price: float
        +category: String
        +popularityRating: int
    }
    
    class Collection {
        +allItems: List~Item~
        +addItem(item: Item): void
        +removeItem(item: Item): void
        +filterByCategory(category: String): List~Item~
        +getPopularItems(): List~Item~
    }
    
    class Transaction {
        +customer: Customer
        +selectedItems: List~Item~
        +totalCost: float
        +date: Date
        +addItem(item: Item): void
        +removeItem(item: Item): void
        +computeTotal(): float
    }
    
    Customer "1" --> "0..*" Transaction : has purchaseHistory
    Transaction "1" o-- "1..*" Item : contains selectedItems
    Collection "1" o-- "0..*" Item : manages allItems
    Customer "1" --> "1" Collection : browses
```