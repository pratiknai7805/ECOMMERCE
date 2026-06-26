# 🛒 Django REST Framework E-Commerce API

A simple E-Commerce REST API built using **Django** and **Django REST Framework**. This project demonstrates CRUD operations, shopping cart management, and checkout functionality.

---

# 🚀 Features

- Product CRUD API
- Add Product to Cart
- Remove Product from Cart
- View Cart Details
- Checkout Order
- Total Price Calculation
- RESTful APIs
- JSON Responses

---

# 🛠 Tech Stack

- Python 3.x
- Django
- Django REST Framework
- SQLite
- Postman (API Testing)

---

# 📂 Project Structure

```
Ecommerce/
│
├── ecommerce/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│
├── mysite/
│
├── manage.py
├── requirements.txt
└── README.md
```

---

# 📦 Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/ecommerce-api.git
```

Move into project

```bash
cd ecommerce-api
```

Create Virtual Environment

```bash
python -m venv myvenv
```

Activate Virtual Environment

Windows

```bash
myvenv\Scripts\activate
```

Linux / Mac

```bash
source myvenv/bin/activate
```

Install Dependencies

```bash
pip install -r requirements.txt
```

Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

Start Server

```bash
python manage.py runserver
```

Server

```
http://127.0.0.1:8000/
```

---

# 📚 API Endpoints

## Products

### Get All Products

```
GET /api/products/
```

### Get Single Product

```
GET /api/products/<id>/
```

### Create Product

```
POST /api/products/
```

Example Body

```json
{
    "name":"Laptop",
    "description":"Dell Laptop",
    "price":"50000.00",
    "stock":10
}
```

---

### Update Product

```
PUT /api/products/<id>/
```

---

### Partial Update

```
PATCH /api/products/<id>/
```

---

### Delete Product

```
DELETE /api/products/<id>/
```

---

# 🛒 Cart APIs

## Add Product to Cart

```
POST /api/cart/add/
```

Example

```json
{
    "product_id":1,
    "quantity":2
}
```

Response

```json
{
    "message":"Added to cart",
    "cart_id":1,
    "quantity":2
}
```

---

## View Cart

```
GET /api/cart/<cart_id>/
```

Example Response

```json
{
    "id":1,
    "items":[
        {
            "id":1,
            "product":1,
            "product_name":"Laptop",
            "price":"50000.00",
            "quantity":2,
            "subtotal":"100000.00"
        }
    ],
    "total":"100000.00",
    "created_at":"2026-06-26T10:00:00Z"
}
```

---

## Remove Product From Cart

```
POST /api/cart/remove/
```

Example

```json
{
    "cart_id":1,
    "product_id":1
}
```

If quantity > 1

- Quantity decreases by 1.

If quantity == 1

- Product is removed from the cart.

---

# 💳 Checkout

```
POST /api/checkout/
```

Example

```json
{
    "cart_id":1
}
```

Response

```json
{
    "id":1,
    "total_amount":"100000.00",
    "is_paid":true
}
```

---

# 🔄 API Workflow

```
Create Product
       │
       ▼
Get Products
       │
       ▼
Add Product to Cart
       │
       ▼
View Cart
       │
       ▼
Remove Product
       │
       ▼
Checkout
```

---

# 📮 API Testing

All APIs were tested using **Postman**.

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/products/ | Get all products |
| GET | /api/products/<id>/ | Get single product |
| POST | /api/products/ | Create product |
| PUT | /api/products/<id>/ | Update product |
| PATCH | /api/products/<id>/ | Partial update |
| DELETE | /api/products/<id>/ | Delete product |
| POST | /api/cart/add/ | Add product to cart |
| GET | /api/cart/<id>/ | View cart |
| POST | /api/cart/remove/ | Remove product from cart |
| POST | /api/checkout/ | Checkout order |

---

# 📷 Sample Response

```json
{
    "id": 4,
    "items": [
        {
            "id": 5,
            "product": 3,
            "product_name": "iPhone 15 Pro",
            "price": 139999.00,
            "quantity": 3,
            "subtotal": 419997.00
        }
    ],
    "total": 419997.00,
    "created_at": "2026-06-26T22:32:00Z"
}
```

---

# 👨‍💻 Author

**Tejal**

Learning Django REST Framework by building real-world projects.

---

# ⭐ Future Improvements

- JWT Authentication
- User Registration & Login
- User-specific Cart
- Wishlist
- Product Categories
- Product Images
- Search & Filtering
- Pagination
- Payment Gateway Integration
- Order History
- Admin Dashboard

---

## ⭐ If you found this project useful, consider giving it a star on GitHub!
