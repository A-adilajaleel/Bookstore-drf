# 📚 Bookstore DRF API

A RESTful Bookstore API built using **Django** and **Django REST Framework (DRF)**.  
This project provides backend APIs for managing books with full CRUD functionality and authentication support.

---

## 🚀 Features

- 📖 Create, Read, Update, Delete Books
- 🔐 Authentication (Token / JWT if configured)
- 👤 User Registration & Login (if implemented)
- 🌐 Django REST Framework Browsable API
- 🗄 SQLite database (default)

---

## 🛠 Tech Stack

- Python 3.x
- Django
- Django REST Framework
- SQLite (default database)

---

## 📁 Project Structure

```
Bookstore-drf/
│
├── bookstore/        # Main project settings
├── books/            # Books app (models, views, serializers)
├── manage.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/A-adilajaleel/Bookstore-drf.git
cd Bookstore-drf
```

### 2️⃣ Create Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate virtual environment:

**Windows**
```bash
venv\Scripts\activate
```

**Mac/Linux**
```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Run Migrations

```bash
python manage.py migrate
```

---

### 5️⃣ Create Superuser

```bash
python manage.py createsuperuser
```

---

### 6️⃣ Run Development Server

```bash
python manage.py runserver
```

Open in browser:

```
http://127.0.0.1:8000/
```

---

## 📌 API Endpoints (Example)

| Method | Endpoint              | Description            |
|--------|----------------------|------------------------|
| GET    | /api/books/          | List all books         |
| POST   | /api/books/          | Create new book        |
| GET    | /api/books/<id>/     | Retrieve book          |
| PUT    | /api/books/<id>/     | Update book            |
| DELETE | /api/books/<id>/     | Delete book            |

*(Modify based on your actual URL configuration)*

---

## 🔐 Authentication (If Enabled)

If token authentication is configured:

- Login to get token
- Use token in headers:

```
Authorization: Token your_token_here
```

---

## 🧪 Testing the API

You can test the API using:

- Django REST Framework Browsable UI
- Postman
- Thunder Client (VS Code Extension)

---

## 📦 Requirements

Example `requirements.txt`:

```
Django
djangorestframework
```

(Add additional packages if used)

---

## 🚀 Deployment Tips

- Set `DEBUG = False` in production
- Use PostgreSQL instead of SQLite
- Store secret keys securely
- Configure allowed hosts

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 🙌 Author

Developed by **A. Adila Jaleel**

---

✨ Happy Coding!
