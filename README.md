# FastAPI CRUD API

Minimal FastAPI CRUD application with PostgreSQL and Alembic migrations.

## Setup

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Environment

Create `.env` file:

```
DATABASE_URL_LOCAL="postgresql+psycopg2://user:password@localhost/dbname"
DATABASE_URL_REMOTE="postgresql+psycopg2://user:password@host:port/dbname?sslmode=require"
```

## Run

```bash
# Apply migrations locally
alembic upgrade head

# Start API
uvicorn app.main:app --reload
```

API documentation is available at: [http://localhost:8000/docs](http://localhost:8000/docs)

## Deploy migrations to remote

```bash
ansible-playbook ansible/playbook.yml
```

## Endpoints

- `GET /` - API information
- `POST /users/` - Create a new user
- `GET /users/` - Retrieve a list of users
- `GET /users/{id}` - Retrieve a user by ID
- `PUT /users/{id}` - Update a user by ID
- `DELETE /users/{id}` - Delete a user by ID
