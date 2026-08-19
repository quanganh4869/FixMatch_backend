# Find Thợ Backend API

## Overview
Backend API cho nền tảng Find Thợ, cung cấp RESTful API cho cả Mobile App và Web App.

## Technology Stack
- Python 3.11+
- FastAPI
- SQLAlchemy
- PostgreSQL
- Alembic
- Pydantic
- JWT Authentication

## Folder Structure
- `app/api`: API Routers
- `app/core`: Configuration, Security, DB session
- `app/models`: SQLAlchemy Models
- `app/schemas`: Pydantic Models (DTO)
- `app/services`: Business Logic
- `app/repositories`: Database Operations
- `app/dependencies`: FastAPI Dependencies (e.g. `get_db`, `get_current_user`)

## Setup & Run Local

1. Start PostgreSQL via Docker:
   ```bash
   docker-compose up -d
   ```

2. Setup Environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Database Migration (nếu có base):
   ```bash
   alembic upgrade head
   ```

4. Start API Server:
   ```bash
   uvicorn app.main:app --reload
   ```

API Docs (Swagger UI): `http://localhost:8000/docs`
