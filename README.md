# King's Mart — E-Shopping Management System

[![Java](https://img.shields.io/badge/Java-22-ED8B00?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![OOP](https://img.shields.io/badge/Design-OOP%20Architecture-2563EB)](#oop-architecture)

Console-based e-commerce management system written in **Java 22**, demonstrating Object-Oriented Programming principles (inheritance, encapsulation, polymorphism, and composition) with separate **Admin**, **Seller**, and **Customer** workflows backed by `Shop` state management.

---

## Table of Contents

- [OOP Architecture](#oop-architecture)
- [Role Capabilities](#role-capabilities)
- [Project Structure](#project-structure)
- [Build & Run](#build--run)
- [Author](#author)

---

## OOP Architecture

```mermaid
classDiagram
    class Person {
        <<abstract>>
        +String name
        +Address address
        +Account account
    }
    Person <|-- Admin
    Person <|-- Customer
    Person <|-- Seller
    Customer *-- Cart
    Customer o-- Order
    Seller o-- Product
    Shop o-- Product
    Shop o-- Order
    Shop o-- Customer
    Shop o-- Seller
    Shop o-- Admin
```

### Core Classes (`src/main/King's_Mart/`)
- **`Person`, `Admin`, `Customer`, `Seller`**: Role hierarchy built on shared identity (`Account`, `Address`).
- **`Shop`**: Central store catalog, user registry, order log, and role-dispatch coordinator.
- **`Product`, `Cart`, `Order`**: Inventory items, customer shopping cart mutations, and checkout order tracking.
- **`Main`**: Interactive CLI driver with role-selection and ANSI console menu flows.

---

## Role Capabilities

| Role | Supported Operations |
| :--- | :--- |
| **Customer** | Browse store catalog, search products, add/update/remove items in `Cart`, checkout orders, view order history |
| **Seller** | Register seller profile, list new `Product` entries, update inventory stock/pricing, view listed items |
| **Admin** | Manage shop accounts/sellers, inspect global catalog & order activity, moderate listings |

---

## Project Structure

```text
King-s-Mart-E-Shopping-Management-System/
├── Kings Mart E-Shoping Management System/
│   ├── pom.xml                        # Maven configuration (Java 22)
│   └── src/main/King's_Mart/
│       ├── Account.java
│       ├── Address.java
│       ├── Admin.java
│       ├── Cart.java
│       ├── Customer.java
│       ├── Main.java                  # CLI entry point
│       ├── Order.java
│       ├── Person.java
│       ├── Product.java
│       ├── Seller.java
│       └── Shop.java
├── .gitattributes
├── .gitignore                         # Ignores target/, *.class, and IDE config
└── README.md
```

---

## Build & Run

### Option 1: Compile and run directly with `javac` / `java` (Java 22+)

```bash
git clone https://github.com/redoy1491/King-s-Mart-E-Shopping-Management-System.git
cd "King-s-Mart-E-Shopping-Management-System/Kings Mart E-Shoping Management System"

mkdir -p out
javac -d out src/main/King\'s_Mart/*.java
java -cp out King's_Mart.Main
```

> Note: Depending on your JDK/OS shell, open `Kings Mart E-Shoping Management System` in IntelliJ IDEA / VS Code and run `Main.java` directly if package directory paths differ under standard Maven (`src/main/java`).

---

## Author

**Ashraful Islam Redoy** — Medical AI Researcher & Final-Year CSE Student, Daffodil International University

- Portfolio: [redoy1491.vercel.app](https://redoy1491.vercel.app/)
- GitHub: [@redoy1491](https://github.com/redoy1491)
- LinkedIn: [linkedin.com/in/redoy1491](https://www.linkedin.com/in/redoy1491/)
