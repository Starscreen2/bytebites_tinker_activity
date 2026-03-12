Client Feature Request
We need to build the backend logic for the ByteBites app. The system needs to manage our customers, tracking their names and their past purchase history so the system can verify they are real users.

These customers need to browse specific food items (like a "Spicy Burger" or "Large Soda"), so we must track the name, price, category, and popularity rating for every item we sell.

We also need a way to manage the full collection of items — a digital list that holds all items and lets us filter by category such as "Drinks" or "Desserts".

Finally, when a user picks items, we need to group them into a single transaction. This transaction object should store the selected items and compute the total cost.


Candidate Classes:

Transaction, Category, Customers, Food_Items


' Classes definition
```mermaid
classDiagram
  class Customer {
    - customerId: int
    - name: string
    - purchaseHistory: List~Transaction~
    --
    + addTransaction(transaction: Transaction): void
    + getPurchaseHistory(): List~Transaction~
    + getName(): string
  }

  class FoodItem {
    - itemId: int
    - name: string
    - price: double
    - category: Category
    - popularityRating: double
    --
    + getName(): string
    + getPrice(): double
    + getCategory(): Category
    + getPopularityRating(): double
    + setPopularityRating(rating: double): void
  }

  class Category {
    - categoryId: int
    - categoryName: string
    --
    + getCategoryName(): string
    + equals(other: Category): boolean
  }

  class Transaction {
    - transactionId: int
    - customer: Customer
    - selectedItems: List~FoodItem~
    - totalCost: double
    - transactionDate: Date
    --
    + addItem(item: FoodItem): void
    + removeItem(item: FoodItem): void
    + getSelectedItems(): List~FoodItem~
    + calculateTotalCost(): double
    + getTotalCost(): double
    + getTransactionDate(): Date
  }

  class Menu {
    - menuId: int
    - allItems: List~FoodItem~
    --
    + addItem(item: FoodItem): void
    + removeItem(item: FoodItem): void
    + getAllItems(): List~FoodItem~
    + filterByCategory(category: Category): List~FoodItem~
    + searchItem(name: string): FoodItem
  }

  Customer "1" -- "0..*" Transaction : creates
  Transaction "1" -- "1..*" FoodItem : contains
  FoodItem "0..*" -- "1" Category : has
  Menu "1" -- "0..*" FoodItem : manages
```

## UML Class Diagram

```mermaid
<!-- ---
id: 0d63c258-3821-4c39-93e0-c4e40d658223
---
classDiagram
    class User {
        +int id
        +string username
        +string email
        +string passwordHash
        +string avatarUrl
        +DateTime createdAt
        +register()
        +login()
        +updateProfile()
    }

    class Recipe {
        +int id
        +string title
        +string description
        +int prepTimeMinutes
        +int cookTimeMinutes
        +int servings
        +string difficulty
        +string imageUrl
        +DateTime createdAt
        +getIngredients()
        +getInstructions()
        +getAverageRating()
    }

    class Ingredient {
        +int id
        +string name
        +string unit
        +float quantity
    }

    class Instruction {
        +int id
        +int stepNumber
        +string description
        +string imageUrl
    }

    class Category {
        +int id
        +string name
        +string description
    }

    class Tag {
        +int id
        +string name
    }

    class Review {
        +int id
        +int rating
        +string comment
        +DateTime createdAt
    }

    class MealPlan {
        +int id
        +string name
        +Date startDate
        +Date endDate
        +addMeal()
        +removeMeal()
        +getShoppingList()
    }

    class MealPlanEntry {
        +int id
        +Date date
        +string mealType
    }

    class ShoppingList {
        +int id
        +string name
        +DateTime generatedAt
        +markItemComplete()
    }

    class ShoppingListItem {
        +int id
        +string name
        +float quantity
        +string unit
        +bool isChecked
    }

    User "1" --> "0..*" Recipe : creates
    User "1" --> "0..*" Review : writes
    User "1" --> "0..*" MealPlan : owns
    User "0..*" --> "0..*" Recipe : saves/favorites

    Recipe "1" --> "1..*" Ingredient : contains
    Recipe "1" --> "1..*" Instruction : has
    Recipe "0..*" --> "1..*" Category : belongs to
    Recipe "0..*" --> "0..*" Tag : tagged with
    Recipe "1" --> "0..*" Review : receives

    MealPlan "1" --> "1..*" MealPlanEntry : contains
    MealPlan "1" --> "0..1" ShoppingList : generates
    MealPlanEntry "0..*" --> "1" Recipe : references

    ShoppingList "1" --> "1..*" ShoppingListItem : contains -->
```