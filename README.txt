FastAPI Hello World
===================

Create virtual environment
-----
python3 -m venv venv


Activate it
-----
source venv/bin/activate

Setup
-----
pip install -r requirements.txt

Start Server
------------
uvicorn main:app --reload

Endpoints
---------
GET /             -> {"message": "Hello, World!"}
GET /hello/{name} -> {"message": "Hello, {name}!"}
GET /docs         -> Swagger UI (interactive API docs)

URL: http://127.0.0.1:8000
