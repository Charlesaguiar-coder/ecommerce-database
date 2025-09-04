# 🗂️ Database Project – Conceptual Model

## 📝 Overview
This project presents a **conceptual database model** for a sample business scenario. The model demonstrates key entities, attributes, and relationships, focusing on real-world business operations like **customers, orders, payments, and deliveries**.

The goal is to provide a clear understanding of how entities interact in a relational database, serving as both a **learning resource** 📚 and a **base for system development** 💻.

## 🖼️ Diagram
The database diagram is available in `diagram.png`. It visually represents:

- **👤 Customers**  
  - Individual (PF) or Legal Entity (PJ)  
  - Each customer can only belong to one type  

- **🛒 Orders**  
  - Linked to customers  
  - Can be assigned to one or multiple responsible persons  

- **💳 Payments**  
  - Multiple payment methods per order  

- **🚚 Delivery**  
  - Includes status and tracking code  

- **🔗 Relationships**  
  - Clear cardinalities show how entities are connected

### 📏 Cardinalities
- **Customer (1,1) → Order (0,N)**  
  One customer can place multiple orders; each order belongs to exactly one customer.  

- **Order (0,N) → Responsible (1,N)**  
  One order can have multiple responsible persons; each responsible can handle multiple orders.  

- **Order (1,1) → Delivery (0,N)**  
  Each order can generate one or more deliveries; each delivery is linked to exactly one order.  

## 🎯 Purpose
This conceptual model is designed to:

- Illustrate **entity relationships** in a structured database  
- Serve as a **reference for database design and learning**  
- Support **system development** by providing a clear data structure  

## ⚠️ Notes
- Only the **conceptual model** is provided; no SQL scripts are included.  
- The diagram was created using **MySQL Workbench** 🛠️.  
- This repository can be used for **educational purposes**, system planning, or as a foundation for implementing a relational database.  

