PRODUCT MANAGEMENT SYSTEM
1. project overview
The project management system is a web based application developed to manage product product efficiently. It allows to add,update,deleteand search products. 
2. Objective
Manage product details.

Perform CRUD operations.

Provide a clean and responsive user interface.

Connect frontend with backend APIs.

3. Technologies Used
Technology

Purpose

HTML

Frontend structure

CSS

Styling

Bootstrap

Responsive design

JavaScript

Application functionality

JSON

Store product data

JSON Server

Backend API

Fetch API

API communication

4. Project Structure

product_management_system/
│
├── index.html
├── style.css
├── script.js
├── db.json
└── README.md

5. Features

Create Product: Add new products.

Read Products: Display available products.

Update Product: Edit existing product details.

Delete Product: Remove products.

Search Product: Search products by name or category.

Dashboard: Display product count and inventory information.

6. Installation and Setup

Step 1: Install Node.js

Download and install Node.js from https://nodejs.org/.

Step 2: Install JSON Server

npm install -g json-server

Step 3: Start the Backend

json-server db.json --port 3000

Step 4: Open the Frontend

Open index.html using the VS Code Live Server extension.

7. API Endpoint

http://localhost:3000/products

8. CRUD Operations

Operation

HTTP Method

Get Products

GET

Add Product

POST

Update Product

PUT

Delete Product

DELETE

9. Data Flow

User interacts with the frontend.

JavaScript handles the user action.

Fetch API sends a request to JSON Server.

JSON Server reads or updates db.json.


10. Conclusion

This project demonstrates basic product management functionality using HTML, CSS, Bootstrap, JavaScript and JSON Server. It provides practical experience with CRUD operations, REST APIs and frontend-backend communication.