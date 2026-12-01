# Product Management System

## 1. Project Overview
The Product Management System is a web-based application developed to manage product information efficiently. It allows users to add, view, update, delete and search products.

## 2. Objectives
- Manage product details.
- Perform CRUD operations.
- Display products in a structured catalog.
- Provide a clean and responsive user interface.
- Connect frontend with backend APIs.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | Styling |
| Bootstrap | Responsive design |
| JavaScript | Application functionality |
| JSON | Store product data |
| JSON Server | Backend API |
| Fetch API | API communication |

## 4. Project Structure

```text
product_management_system/
│
├── index.html
├── style.css
├── script.js
├── db.json
└── README.md
```

## 5. Features

1. **Create Product:** Add new products.
2. **Read Products:** Display available products.
3. **Update Product:** Edit existing product details.
4. **Delete Product:** Remove products.
5. **Search Product:** Search products by name or category.
6. **Dashboard:** Display product count and inventory information.

## 6. Installation and Setup

### Step 1: Install Node.js
Download and install Node.js from https://nodejs.org/.

### Step 2: Install JSON Server

```bash
npm install -g json-server
```

### Step 3: Start the Backend

```bash
json-server db.json --port 3000
```

### Step 4: Open the Frontend

Open `index.html` using the VS Code Live Server extension.

## 7. API Endpoint

```text
http://localhost:3000/products
```

## 8. CRUD Operations

| Operation | HTTP Method |
|---|---|
| Get Products | GET |
| Add Product | POST |
| Update Product | PUT |
| Delete Product | DELETE |

## 9. Data Flow

1. User interacts with the frontend.
2. JavaScript handles the user action.
3. Fetch API sends a request to JSON Server.
4. JSON Server reads or updates `db.json`.
5. Updated product information is displayed on the webpage.

## 10. Conclusion

This project demonstrates basic product management functionality using HTML, CSS, Bootstrap, JavaScript and JSON Server. It provides practical experience with CRUD operations, REST APIs and frontend-backend communication.