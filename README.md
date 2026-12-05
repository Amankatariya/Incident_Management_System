# Incident Management System

REST APIs for an Incident Management System, built using Django REST Framework and MySQL. It supports user registration, login, and CRUD operations for incidents with unique ID generation, editable statuses, and secure access control — ensuring only creators can modify their incidents.

## Features
- User registration and login
- CRUD operations for incidents
- Unique ID generation for every incident
- Editable incident statuses
- Secure access control — only the creator can modify their incident

## Tech Stack
Python · Django REST Framework · MySQL

## Run Locally
```bash
git clone https://github.com/Amankatariya/Incident_Managemant_System.git
cd Incident_Managemant_System
pip install django djangorestframework mysqlclient
# configure your MySQL database in settings.py
python manage.py migrate
python manage.py runserver
```
