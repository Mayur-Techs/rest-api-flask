# 👨‍💻 User Management REST API with Flask

## 🔍 Objective
This project is part of the Python Developer Internship program by ProsKiesHub & Ministry of MSME. The goal is to create a REST API that manages user data using Flask.

## 🛠 Tools Used
- Python
- Flask (Web Framework)
- Postman / Curl (for API testing)

## 📦 Features
- 🔹 Add a user (POST)
- 🔹 View all users (GET)
- 🔹 View a specific user by ID (GET)
- 🔹 Update user info (PUT)
- 🔹 Delete a user (DELETE)
- 🔹 Data stored in in-memory dictionary (no DB needed)

## 📂 API Endpoints

| Method | Endpoint           | Description              |
|--------|--------------------|--------------------------|
| GET    | `/users`           | Get list of all users    |
| GET    | `/users/<id>`      | Get user by ID           |
| POST   | `/users`           | Create a new user        |
| PUT    | `/users/<id>`      | Update existing user     |
| DELETE | `/users/<id>`      | Delete a user            |

## 📨 Sample JSON for POST/PUT

```json
{
  "id": "001",
  "name": "Mayur Nikumbh",
  "email": "mayur@example.com"
}
