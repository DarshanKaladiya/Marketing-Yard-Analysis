# 📊 Market Data API System

## 📌 Overview
The Market Data API System is a backend application developed using Django that provides structured access to agricultural market (mandi) data through RESTful APIs. It enables efficient storage, retrieval, and analysis of commodity price data across different locations and time periods.

## 🚀 Features
- 🔗 RESTful API endpoints for accessing market data  
- 🗂️ Store and manage mandi records in database  
- 📊 Filter data by year, commodity, and location  
- 🔄 Insert and retrieve data dynamically  
- 🧩 Easily integrable with web and mobile applications  

## 🛠️ Tech Stack
- Backend: Python (Django)  
- Database: MySQL  
- API: Django REST Framework  

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd Market-Data-API-System
````

### 2. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. Run the server

```bash
python manage.py runserver
```

### 6. Access API

```bash
http://127.0.0.1:8000/
```

## 📡 API Usage Example

### Get all records

```
GET /api/market-data/
```

### Filter by year

```
GET /api/market-data/?year=2023
```

### Filter by location

```
GET /api/market-data/?location=Rajkot
```

## 🎯 Purpose

The goal of this project is to provide a scalable backend system for managing and analyzing agricultural market data, making it easy to integrate with other applications.

## 📌 Future Improvements

* Add authentication & authorization
* Improve filtering and search capabilities
* Add data visualization dashboard
* Deploy API for public access

## 👨‍💻 Author

**Darshan Kaladiya** - www.linkedin.com/in/darshan-kaladiya-968093346
