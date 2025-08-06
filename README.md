# User Management REST API – Flask Project

This is a simple REST API built using *Python (Flask)* that allows you to manage users' data with basic CRUD operations.

> This is submitted as *Task 4* under the Web Developer Internship (Backend) at BroskiesHub.

---

## Features

- ✅ View all users (GET)
- ✅ View a single user by ID (GET)
- ✅ Add new users (POST)
- ✅ Update existing users (PUT)
- ✅ Delete users (DELETE)
- ✅ Tested with Postman
- ✅ In-memory data storage using dictionary

---

## Tools & Tech Stack

- Python 3
- Flask
- Postman (for API testing)
- curl (optional for terminal testing)

---

## Folder Structure :
Task-4/ │ ├── app.py              # Main Flask application
 ├── venv/               # Virtual environment (optional in GitHub) 
 └── README.md           # Project overview and usage instructions

 ---

## API Endpoints

| Method | Endpoint         | Description               |
|--------|------------------|---------------------------|
| GET    | /users         | Get all users             |
| GET    | /users/<id>    | Get a user by ID          |
| POST   | /users         | Add a new user            |
| PUT    | /users/<id>    | Update user by ID         |
| DELETE | /users/<id>    | Delete user by ID         |

---

## Example JSON Format

###  Add User (POST)

```json
POST /users
Content-Type: application/json

{
  "id": 1,
  "name": "Nitin",
  "email": "nitin@example.com"
}