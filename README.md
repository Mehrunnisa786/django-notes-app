
# Django Notes App 📝🚀

![Django](https://img.shields.io/badge/Framework-Django-092E20?style=for-the-badge&logo=django)
![Python](https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite)
![Bootstrap](https://img.shields.io/badge/UI-Bootstrap-7952B3?style=for-the-badge&logo=bootstrap)
![GitHub](https://img.shields.io/badge/Version_Control-GitHub-black?style=for-the-badge&logo=github)

---

# 📌 Overview

This project is a **Django-based Notes Management Application** that allows users to create, manage, update, and delete notes efficiently.

The application demonstrates core Django concepts such as:

- Django Models
- Views & Templates
- CRUD Operations
- User Authentication
- Database Integration
- Static Files Handling
- Django Admin Panel
- URL Routing

The project is designed to help understand full-stack web application development using Django and Python.

Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. ([github.com](https://github.com/django/django?utm_source=chatgpt.com))

---

# 🚀 Features

- Create Notes
- Edit Notes
- Delete Notes
- View Notes
- User Authentication
- Responsive UI
- Django Admin Panel
- Database Integration
- CRUD Functionality
- Secure Backend Logic

## Requirements
1. Python 3.9
2. Node.js
3. React

## Installation
1. Clone the repository
```
git clone https://github.com/LondheShubham153/django-notes-app.git
```

2. Build the app
```
docker build -t notes-app .
```

3. Run the app
```
docker run -d -p 8000:8000 notes-app:latest
```

## Nginx

Install Nginx reverse proxy to make this application available

`sudo apt-get update`
`sudo apt install nginx`

---

# 🏗️ Application Architecture

```text
User → Django Views → Models → Database
               ↓
          HTML Templates
