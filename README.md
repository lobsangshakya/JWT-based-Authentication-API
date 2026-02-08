# JWT Authentication API with FastAPI

A simple **backend-only** FastAPI project demonstrating **JWT-based authentication**
and **route protection** using dependency injection.

This project focuses on authentication logic and API design and does not include
any frontend components.

---

## Features

- User login using dummy credentials
- JWT generation (Header.Payload.Signature)
- Secure password hashing
- Protected routes using FastAPI Dependency Injection
- Token validation and user extraction from JWT
- Interactive API documentation using Swagger UI

---

## Tech Stack

- FastAPI
- Pydantic
- JWT (python-jose)
- Uvicorn
- Passlib (bcrypt)

---

## Project Structure


├── main.py # FastAPI app and API routes

├── auth.py # JWT creation, validation, and password hashing

├── models.py # Pydantic models

├── dependencies.py # Authentication dependencies

├── database.py # Dummy in-memory database

├── assets/ # Request/Response screenshots

└── README.md


---

## Getting Started

```bash
# 1. Clone the repository
git clone <repository-url>
cd JWT-based-Authentication-API

# 2. Create virtual environment (optional but recommended)
python -m venv venv

# Activate virtual environment (Linux / macOS)
source venv/bin/activate

# Activate virtual environment (Windows)
venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the application
uvicorn main:app --reload

# 5. Open API documentation in browser
# http://localhost:8000/docs
