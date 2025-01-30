# Stores-Inventory Wiki

## Overview
The **Inventory Store** is a Spring-based application designed to manage the stock of products. It is a generalized system and does not follow a specific format for the type of products it handles. Currently, the system consists of a simple entity and uses a MySQL database.

### Product Entity
The core entity in the application is the **Product**, which contains the following fields:
- **ID**: A unique identifier for each product.
- **Name**: The name of the product.
- **Description**: A brief description of the product.
- **Price**: The cost of the product.
- **Quantity**: The amount of the product in stock.

### Functionality
The application supports the following operations:
- **Add New Products**: Add a new product to the inventory.
- **Update Existing Products**: Modify the details of an existing product.
- **Retrieve Products**: Query the database to retrieve details of products.
- **Delete Products**: Completely remove a product from the inventory.

### Architecture
- **Backend**: Java-based Spring backend, providing the necessary logic to interact with the database.
- **Frontend**: The frontend can either use **Thymeleaf** or **React.js**, depending on preference.
  
### Users
The system is designed to support multiple types of users:
- **Administrative User**: The owner of the store, who has full control over the inventory.
- **Customer**: A user who can query the database to view products.

All users interact with the same database, ensuring consistency across the system.