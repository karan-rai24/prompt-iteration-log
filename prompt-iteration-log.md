# Prompt Iteration Log

**Task:** Learn how to connect FastAPI to MySQL and build a CRUD API
**Source:** FL-01 Target Task — Learning Python & Backend Development

---

# Version 0 — Naive Prompt

## Technique Applied
None (baseline)

## Prompt
```
Teach me FastAPI with MySQL.
```

## Output

> FastAPI is a modern Python web framework for building APIs. To use it with MySQL, you need:
> 
> 1. Install FastAPI and uvicorn: `pip install fastapi uvicorn`
> 2. Install a MySQL driver: `pip install sqlalchemy mysqlclient`
> 3. Set up your database connection using SQLAlchemy
> 4. Create models and endpoints
> 
> Here's a quick example:
> ```python
> from fastapi import FastAPI
> from sqlalchemy import create_engine
> 
> app = FastAPI()
> DATABASE_URL = "mysql://user:password@localhost/dbname"
> engine = create_engine(DATABASE_URL)
> 
> @app.get("/")
> def read_root():
>     return {"Hello": "World"}
> ```
> 
> You can define models, run migrations, and build CRUD endpoints on top of this.

## What changed
No technique applied yet — this is the naive baseline.

## What improved
Gave a basic roadmap: install, connect, models, endpoints.

## What still failed
- Assumed prior knowledge of SQLAlchemy
- No concrete CRUD example
- No explanation — just a skeleton
- No mention of `.env`, migrations, or error handling

## What I'll try next
Add **Role Assignment** — ask it to act as a tutor who teaches step by step.

---

# Version 1 — Role Assignment

## Technique Applied
Role assignment

## Prompt
```
You are a backend development tutor. Teach me how to connect FastAPI to MySQL and build a CRUD API.
```

## Output

> I'm your backend tutor. Let's learn FastAPI + MySQL step by step.
>
> **Step 1: Install the tools**
> ```bash
> pip install fastapi uvicorn sqlalchemy pymysql
> ```
>
> **Step 2: Project structure**
> ```
> project/
> ├── main.py
> ├── database.py
> ├── models.py
> └── schemas.py
> ```
>
> **Step 3: database.py** — connection
> ```python
> from sqlalchemy import create_engine
> from sqlalchemy.orm import sessionmaker
>
> DATABASE_URL = "mysql+pymysql://root:password@localhost:3306/testdb"
> engine = create_engine(DATABASE_URL)
> SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
> ```
>
> **Step 4: models.py** — define a User table
> ```python
> from sqlalchemy import Column, Integer, String
> from database import engine
> from sqlalchemy.ext.declarative import declarative_base
>
> Base = declarative_base()
>
> class User(Base):
>     __tablename__ = "users"
>     id = Column(Integer, primary_key=True, index=True)
>     name = Column(String(100))
>     email = Column(String(100), unique=True)
>
> Base.metadata.create_all(bind=engine)
> ```
>
> **Step 5: main.py** — CRUD routes
> ```python
> from fastapi import FastAPI, Depends
> from sqlalchemy.orm import Session
> from database import SessionLocal
> from models import User
> from pydantic import BaseModel
>
> app = FastAPI()
>
> class UserCreate(BaseModel):
>     name: str
>     email: str
>
> def get_db():
>     db = SessionLocal()
>     try:
>         yield db
>     finally:
>         db.close()
>
> @app.post("/users/")
> def create_user(user: UserCreate, db: Session = Depends(get_db)):
>     db_user = User(name=user.name, email=user.email)
>     db.add(db_user)
>     db.commit()
>     db.refresh(db_user)
>     return db_user
>
> @app.get("/users/")
> def read_users(db: Session = Depends(get_db)):
>     return db.query(User).all()
> ```
>
> Try running this with `uvicorn main:app --reload` and test with curl.

## What changed
Added role assignment — told the AI to act as a tutor.

## What improved
- Structured output with clear steps and file-by-file breakdown
- Included actual working code, not just skeleton
- Better project organization guidance

## What still failed
- No explanation of *why* each piece works
- Hardcoded credentials (bad practice)
- No .env or environment variable handling
- No error handling or edge cases

## What I'll try next
Add **Context and Motivation** — explain why I need this and what I already know.

---

# Version 2 — Context and Motivation

## Technique Applied
Context and motivation

## Prompt
```
You are a backend development tutor. I'm a CS student who knows Python basics (functions, classes, lists, dicts) and basic SQL (SELECT, INSERT, UPDATE, DELETE). I've built one small FastAPI app with an in-memory list. Now I want to level up by connecting FastAPI to a real MySQL database. My goal is to build a task manager API that stores data persistently. Teach me how to connect FastAPI to MySQL, explaining each piece so I understand what it does.
```

## Output

> Perfect — you already have the foundation. Let me connect what you know to what you're about to learn.
>
> **What's new here?**
> Previously with an in-memory list, data vanishes when the server stops. MySQL gives you persistence. SQLAlchemy is the bridge between your Python code and the MySQL database.
>
> **The key pieces:**
> 1. **Engine** — a connection pool. Think of it like a phone line to your database that stays open.
> 2. **Session** — a single conversation on that line. You open it, do work, close it.
> 3. **Model** — a Python class that maps to a MySQL table. Each attribute is a column.
> 4. **Schema (Pydantic)** — validates data coming into your API before it touches the database.
>
> **Project structure:**
> ```
> task-manager/
> ├── main.py          # FastAPI app and routes
> ├── database.py      # Engine + Session setup
> ├── models.py        # SQLAlchemy table definitions
> ├── schemas.py       # Pydantic request/response models
> └── .env             # Credentials (never commit this)
> ```
>
> **database.py explained:**
> ```python
> from sqlalchemy import create_engine
> from sqlalchemy.orm import sessionmaker
> from sqlalchemy.ext.declarative import declarative_base
> import os
> from dotenv import load_dotenv
>
> load_dotenv()
>
> DATABASE_URL = os.getenv("DATABASE_URL")  # reads from .env
> engine = create_engine(DATABASE_URL)
> SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
> Base = declarative_base()
> ```
>
> Why `autocommit=False`? You want to control when data is saved. `autoflush=False` means data isn't pushed to the DB until you explicitly call `commit()`. This prevents partial writes.
>
> **models.py:**
> ```python
> from database import Base
> from sqlalchemy import Column, Integer, String, Boolean
>
> class Task(Base):
>     __tablename__ = "tasks"
>     id = Column(Integer, primary_key=True, index=True)
>     title = Column(String(200), nullable=False)
>     completed = Column(Boolean, default=False)
> ```
>
> **Your .env file:**
> ```
> DATABASE_URL=mysql+pymysql://root:password@localhost:3306/taskdb
> ```
>
> Add `.env` to `.gitignore` immediately — this keeps your credentials safe.
>
> **Running it:**
> The first time you run your app, SQLAlchemy creates the table automatically if it doesn't exist (add `Base.metadata.create_all(bind=engine)` in main.py).

## What changed
Added context about my skill level and motivation (building a task manager with persistence).

## What improved
- Output connected to what I already know (in-memory → persistent)
- Explained *why* each component exists (engine = phone line, session = conversation)
- Introduced best practices (.env, .gitignore) naturally
- Felt like a real lesson, not just code

## What still failed
- Only showed CREATE — missing Read/Update/Delete examples
- No exercises or practice to reinforce learning
- No error handling or common pitfalls

## What I'll try next
Add **Few-Shot Examples** — show working patterns for all CRUD operations.

---

# Version 3 — Few-Shot Examples

## Technique Applied
Few-shot examples

## Prompt
```
You are a backend development tutor. I'm a CS student who knows Python basics and basic SQL. I've built one small FastAPI app with an in-memory list. Now I want to connect FastAPI to MySQL for a task manager.

Here's what I already understand:
- In-memory: tasks = [], POST adds to list, GET returns list
- I need persistent storage with MySQL + SQLAlchemy

Show me complete CRUD examples for a Task model with these fields: id, title, description, completed, created_at.

Example format I want to see:
===== CREATE =====
[code + explanation]

===== READ =====
[code + explanation for both single item and list]

===== UPDATE =====
[code + explanation]

===== DELETE =====
[code + explanation]

Include for each: the curl command to test it.
```

## Output

> Let me map each CRUD operation from what you already know (in-memory) to database-backed.
>
> ===== CREATE =====
> **In-memory version:** `tasks.append(new_task)`
> **Database version:**
> ```python
> @app.post("/tasks/", response_model=schemas.Task)
> def create_task(task: schemas.TaskCreate, db: Session = Depends(get_db)):
>     db_task = models.Task(**task.model_dump())
>     db.add(db_task)
>     db.commit()
>     db.refresh(db_task)  # fetches auto-generated id + created_at from DB
>     return db_task
> ```
> **Test it:**
> ```bash
> curl -X POST http://localhost:8000/tasks/ \
>   -H "Content-Type: application/json" \
>   -d '{"title": "Learn FastAPI", "description": "Build a CRUD app", "completed": false}'
> ```
> **Why this works:** `db.add()` queues the insert, `db.commit()` executes it, `db.refresh()` reads back DB-generated fields.
>
> ===== READ (all) =====
> **In-memory:** `return tasks`
> **Database:**
> ```python
> @app.get("/tasks/", response_model=list[schemas.Task])
> def read_tasks(db: Session = Depends(get_db)):
>     return db.query(models.Task).all()
> ```
>
> ===== READ (single) =====
> **In-memory:** `next(t for t in tasks if t.id == id)`
> **Database:**
> ```python
> @app.get("/tasks/{task_id}", response_model=schemas.Task)
> def read_task(task_id: int, db: Session = Depends(get_db)):
>     task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not task:
>         raise HTTPException(status_code=404, detail="Task not found")
>     return task
> ```
> **Test it:**
> ```bash
> curl http://localhost:8000/tasks/1
> ```
> **Why `.first()`?** Returns None if not found (vs `.all()` which returns empty list). Then we check and raise 404.
>
> ===== UPDATE =====
> **In-memory:** `tasks[index] = updated_task`
> **Database:**
> ```python
> @app.put("/tasks/{task_id}", response_model=schemas.Task)
> def update_task(task_id: int, task: schemas.TaskCreate, db: Session = Depends(get_db)):
>     db_task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not db_task:
>         raise HTTPException(status_code=404, detail="Task not found")
>     for key, value in task.model_dump().items():
>         setattr(db_task, key, value)
>     db.commit()
>     db.refresh(db_task)
>     return db_task
> ```
> **Test it:**
> ```bash
> curl -X PUT http://localhost:8000/tasks/1 \
>   -H "Content-Type: application/json" \
>   -d '{"title": "Updated title", "description": "Updated desc", "completed": true}'
> ```
> **Pattern:** Fetch → modify fields → commit. The `setattr` loop updates only the fields provided.
>
> ===== DELETE =====
> **In-memory:** `tasks.pop(index)`
> **Database:**
> ```python
> @app.delete("/tasks/{task_id}")
> def delete_task(task_id: int, db: Session = Depends(get_db)):
>     db_task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not db_task:
>         raise HTTPException(status_code=404, detail="Task not found")
>     db.delete(db_task)
>     db.commit()
>     return {"message": "Task deleted"}
> ```
> **Test it:**
> ```bash
> curl -X DELETE http://localhost:8000/tasks/1
> ```

## What changed
Added few-shot examples — showed the in-memory → database mapping pattern explicitly.

## What improved
- CRUD operations were complete with matching curl commands
- Side-by-side comparison (in-memory vs database) made the transition clear
- Included error handling (404 for missing tasks)
- Each operation came with a why note

## What still failed
- No output structure/format — explanations mixed with code
- Schemas and models were referenced but not shown in the file
- Response was long and hard to scan

## What I'll try next
Add **Output Structure** constraints — ask for a consistent format with clear sections.

---

# Version 4 — Output Structure

## Technique Applied
Output structure

## Prompt
```
You are a backend development tutor. I'm a CS student who knows Python basics and basic SQL. I've built one FastAPI app with in-memory storage. Now I want to connect FastAPI to MySQL for a task manager with full CRUD.

Teach me in this exact format:

## Section 1: Files I Need
List every file I need to create, with a one-line purpose for each.

## Section 2: database.py
Full code + what each line does.

## Section 3: models.py
Full code + table explanation.

## Section 4: schemas.py
Full code + why Pydantic models are separate from SQLAlchemy models.

## Section 5: main.py (CRUD)
Full code for all 5 routes:
- POST /tasks/
- GET /tasks/
- GET /tasks/{id}
- PUT /tasks/{id}
- DELETE /tasks/{id}

Each route must include the matching curl command to test it.

## Section 6: .env and .gitignore
What goes in each and why.

## Section 7: Run It
The exact terminal commands to start the app and test every endpoint.
```

## Output

> ## Section 1: Files I Need
> | File | Purpose |
> |------|---------|
> | `database.py` | MySQL connection + session setup |
> | `models.py` | SQLAlchemy table definitions |
> | `schemas.py` | Pydantic models for request/response validation |
> | `main.py` | FastAPI app with route handlers |
> | `.env` | Database credentials (secret, gitignored) |
> | `.gitignore` | Files to exclude from Git |
> | `requirements.txt` | Python dependencies |
>
> ## Section 2: database.py
> ```python
> from sqlalchemy import create_engine
> from sqlalchemy.orm import sessionmaker
> from sqlalchemy.ext.declarative import declarative_base
> from dotenv import load_dotenv
> import os
>
> load_dotenv()                                      # reads .env file
> DATABASE_URL = os.getenv("DATABASE_URL")           # "mysql+pymysql://user:pass@host/db"
> engine = create_engine(DATABASE_URL)               # connection pool to MySQL
> SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
> Base = declarative_base()                          # base class for models
> ```
>
> ## Section 3: models.py
> ```python
> from database import Base
> from sqlalchemy import Column, Integer, String, Boolean, DateTime
> from datetime import datetime, timezone
>
> class Task(Base):
>     __tablename__ = "tasks"
>     id = Column(Integer, primary_key=True, index=True)
>     title = Column(String(200), nullable=False)
>     description = Column(String(500), nullable=True)
>     completed = Column(Boolean, default=False)
>     created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
> ```
> Each attribute = a column. `nullable=False` means the field is required.
>
> ## Section 4: schemas.py
> ```python
> from pydantic import BaseModel
> from datetime import datetime
> from typing import Optional
>
> class TaskCreate(BaseModel):
>     title: str
>     description: Optional[str] = None
>     completed: bool = False
>
> class Task(TaskCreate):
>     id: int
>     created_at: datetime
>     model_config = {"from_attributes": True}
> ```
> **Why separate?** SQLAlchemy models = database rows. Pydantic schemas = API contract. They look similar but serve different purposes. `TaskCreate` defines what the client sends. `Task` defines what the API returns (includes id + created_at). `from_attributes=True` lets Pydantic read from SQLAlchemy objects directly.
>
> ## Section 5: main.py
> ```python
> from fastapi import FastAPI, Depends, HTTPException
> from sqlalchemy.orm import Session
> from database import engine, SessionLocal, Base
> import models
> import schemas
>
> Base.metadata.create_all(bind=engine)  # creates tables on startup
>
> app = FastAPI()
>
> def get_db():
>     db = SessionLocal()
>     try:
>         yield db
>     finally:
>         db.close()
>
> @app.post("/tasks/", response_model=schemas.Task)
> def create_task(task: schemas.TaskCreate, db: Session = Depends(get_db)):
>     db_task = models.Task(**task.model_dump())
>     db.add(db_task)
>     db.commit()
>     db.refresh(db_task)
>     return db_task
> # curl -X POST http://localhost:8000/tasks/ -H "Content-Type: application/json" -d '{"title":"Test","description":"My task"}'
>
> @app.get("/tasks/", response_model=list[schemas.Task])
> def read_tasks(db: Session = Depends(get_db)):
>     return db.query(models.Task).all()
> # curl http://localhost:8000/tasks/
>
> @app.get("/tasks/{task_id}", response_model=schemas.Task)
> def read_task(task_id: int, db: Session = Depends(get_db)):
>     task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not task:
>         raise HTTPException(status_code=404, detail="Task not found")
>     return task
> # curl http://localhost:8000/tasks/1
>
> @app.put("/tasks/{task_id}", response_model=schemas.Task)
> def update_task(task_id: int, task: schemas.TaskCreate, db: Session = Depends(get_db)):
>     db_task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not db_task:
>         raise HTTPException(status_code=404, detail="Task not found")
>     for key, value in task.model_dump().items():
>         setattr(db_task, key, value)
>     db.commit()
>     db.refresh(db_task)
>     return db_task
> # curl -X PUT http://localhost:8000/tasks/1 -H "Content-Type: application/json" -d '{"title":"Updated","completed":true}'
>
> @app.delete("/tasks/{task_id}")
> def delete_task(task_id: int, db: Session = Depends(get_db)):
>     db_task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not db_task:
>         raise HTTPException(status_code=404, detail="Task not found")
>     db.delete(db_task)
>     db.commit()
>     return {"message": "Task deleted"}
> # curl -X DELETE http://localhost:8000/tasks/1
> ```
>
> ## Section 6: .env and .gitignore
> **`.env`:**
> ```
> DATABASE_URL=mysql+pymysql://root:yourpassword@localhost:3306/taskdb
> ```
>
> **`.gitignore`:**
> ```
> __pycache__/
> .env
> *.pyc
> ```
> The `.env` file contains secrets. `.gitignore` ensures you never commit them.
>
> ## Section 7: Run It
> ```bash
> pip install fastapi uvicorn sqlalchemy pymysql python-dotenv
> mysql -u root -p -e "CREATE DATABASE taskdb"
> uvicorn main:app --reload
> # test in another terminal:
> curl -X POST http://localhost:8000/tasks/ -H "Content-Type: application/json" -d '{"title":"Learn FastAPI","description":"Build CRUD"}'
> curl http://localhost:8000/tasks/
> curl http://localhost:8000/tasks/1
> curl -X PUT http://localhost:8000/tasks/1 -H "Content-Type: application/json" -d '{"title":"Done","completed":true}'
> curl -X DELETE http://localhost:8000/tasks/1
> ```

## What changed
Added strict output structure — forced a consistent 7-section format.

## What improved
- Extremely easy to follow — each section has one job
- No hunting for information, everything has a predictable location
- .env and .gitignore were explicitly called out
- curl commands embedded next to each route

## What still failed
- No error handling for database connection failures
- No exercises to reinforce learning
- Some sections are passive reading, not active learning

## What I'll try next
Add **Step Decomposition** — break the learning into actionable steps with exercises.

---

# Version 5 — Step Decomposition

## Technique Applied
Step decomposition

## Prompt
```
You are a backend development tutor. I'm a CS student who knows Python basics and basic SQL. I've built one FastAPI app with in-memory storage. Now I want to connect FastAPI to MySQL for a task manager with full CRUD.

Break this down into 5 small steps. For each step:
1. Tell me exactly what to do (one small task)
2. Show me the code
3. Tell me how to test it
4. Give me a 2-minute exercise to do before moving on

Do not skip ahead. Wait for me to complete each step before moving to the next.

Step 1: Set up the project and install dependencies
Step 2: Create database.py with the connection
Step 3: Create models.py and schemas.py
Step 4: Build the CRUD routes one at a time (POST, then GET, then PUT/DELETE)
Step 5: Test everything end-to-end
```

## Output

> Let's go step by step. Complete each one before reading the next.
>
> ---
> **Step 1: Project setup**
>
> Create a folder and install dependencies:
> ```bash
> mkdir task-manager && cd task-manager
> pip install fastapi uvicorn sqlalchemy pymysql python-dotenv
> ```
> Create these empty files:
> ```
> touch main.py database.py models.py schemas.py .env .gitignore
> ```
>
> **Your turn:** Run the commands above. Type "done" when you finish.
>
> *(If I were a real tutor, I'd wait here. For the log, I'll continue assuming each step is completed.)*
>
> ---
> **Step 2: database.py — the connection**
>
> Write this into `database.py`:
> ```python
> from sqlalchemy import create_engine
> from sqlalchemy.orm import sessionmaker
> from sqlalchemy.ext.declarative import declarative_base
> from dotenv import load_dotenv
> import os
>
> load_dotenv()
> DATABASE_URL = os.getenv("DATABASE_URL")
> engine = create_engine(DATABASE_URL)
> SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
> Base = declarative_base()
> ```
>
> Write your `.env`:
> ```
> DATABASE_URL=mysql+pymysql://root:password@localhost:3306/taskdb
> ```
>
> **2-minute exercise:** Open MySQL and run `CREATE DATABASE taskdb;`. Then open a Python shell and try `from database import engine`. If no error, you connected successfully.
>
> ---
> **Step 3: models.py and schemas.py**
>
> `models.py`:
> ```python
> from database import Base
> from sqlalchemy import Column, Integer, String, Boolean, DateTime
> from datetime import datetime, timezone
>
> class Task(Base):
>     __tablename__ = "tasks"
>     id = Column(Integer, primary_key=True, index=True)
>     title = Column(String(200), nullable=False)
>     description = Column(String(500))
>     completed = Column(Boolean, default=False)
>     created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
> ```
>
> `schemas.py`:
> ```python
> from pydantic import BaseModel
> from datetime import datetime
> from typing import Optional
>
> class TaskCreate(BaseModel):
>     title: str
>     description: Optional[str] = None
>     completed: bool = False
>
> class Task(TaskCreate):
>     id: int
>     created_at: datetime
>     model_config = {"from_attributes": True}
> ```
>
> **2-minute exercise:** Add a new column `priority` (Integer) to the Task model and add it to both schemas. Try it yourself.
>
> ---
> **Step 4: CRUD routes one by one**
>
> **4a: GET /tasks/ (list all)**
> ```python
> from fastapi import FastAPI, Depends
> from sqlalchemy.orm import Session
> from database import engine, SessionLocal, Base
> import models, schemas
>
> Base.metadata.create_all(bind=engine)
> app = FastAPI()
>
> def get_db():
>     db = SessionLocal()
>     try:
>         yield db
>     finally:
>         db.close()
>
> @app.get("/tasks/", response_model=list[schemas.Task])
> def read_tasks(db: Session = Depends(get_db)):
>     return db.query(models.Task).all()
> ```
> **Test:** Run `uvicorn main:app --reload` and visit `http://localhost:8000/tasks/`. You should see `[]`.
>
> **4b: POST /tasks/ (create)**
> Add to main.py:
> ```python
> @app.post("/tasks/", response_model=schemas.Task)
> def create_task(task: schemas.TaskCreate, db: Session = Depends(get_db)):
>     db_task = models.Task(**task.model_dump())
>     db.add(db_task)
>     db.commit()
>     db.refresh(db_task)
>     return db_task
> ```
> **Test:** `curl -X POST http://localhost:8000/tasks/ -H "Content-Type: application/json" -d '{"title":"First task"}'`
>
> **4c: GET /tasks/{id} (read one)**
> ```python
> from fastapi import HTTPException
>
> @app.get("/tasks/{task_id}", response_model=schemas.Task)
> def read_task(task_id: int, db: Session = Depends(get_db)):
>     task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not task:
>         raise HTTPException(status_code=404, detail="Task not found")
>     return task
> ```
> **Test:** `curl http://localhost:8000/tasks/1`
>
> **4d: PUT /tasks/{id} (update)**
> ```python
> @app.put("/tasks/{task_id}", response_model=schemas.Task)
> def update_task(task_id: int, task: schemas.TaskCreate, db: Session = Depends(get_db)):
>     db_task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not db_task:
>         raise HTTPException(status_code=404)
>     for key, value in task.model_dump().items():
>         setattr(db_task, key, value)
>     db.commit()
>     db.refresh(db_task)
>     return db_task
> ```
> **Test:** `curl -X PUT http://localhost:8000/tasks/1 -H "Content-Type: application/json" -d '{"title":"Updated","completed":true}'`
>
> **4e: DELETE /tasks/{id}**
> ```python
> @app.delete("/tasks/{task_id}")
> def delete_task(task_id: int, db: Session = Depends(get_db)):
>     task = db.query(models.Task).filter(models.Task.id == task_id).first()
>     if not task:
>         raise HTTPException(status_code=404)
>     db.delete(task)
>     db.commit()
>     return {"message": "Deleted"}
> ```
> **Test:** `curl -X DELETE http://localhost:8000/tasks/1`
>
> ---
> **Step 5: End-to-end test**
>
> ```bash
> # 1. Create two tasks
> curl -X POST http://localhost:8000/tasks/ -H "Content-Type: application/json" -d '{"title":"Learn SQLAlchemy"}'
> curl -X POST http://localhost:8000/tasks/ -H "Content-Type: application/json" -d '{"title":"Build portfolio","description":"Deploy to production"}'
>
> # 2. List all
> curl http://localhost:8000/tasks/
>
> # 3. Get one
> curl http://localhost:8000/tasks/1
>
> # 4. Update
> curl -X PUT http://localhost:8000/tasks/1 -H "Content-Type: application/json" -d '{"title":"Master SQLAlchemy","completed":false}'
>
> # 5. Delete
> curl -X DELETE http://localhost:8000/tasks/2
>
> # 6. Verify
> curl http://localhost:8000/tasks/
> ```

## What changed
Added step decomposition — broken into 5 sequential steps with exercises between each.

## What improved
- Active learning — exercises force me to write code, not just read it
- Each step is small enough to complete in 2-5 minutes
- Tests are built into every step so I know immediately if something failed
- The "Your turn" checkpoint format builds confidence

## What still failed
- Some exercises are too vague ("add priority column" — but what value?)
- No error scenarios (what if MySQL isn't running? what if port is wrong?)
- Assumes MySQL is already installed and configured

## Final prompt after all iterations
(Will be refined into the reusable template below.)

---

# Final Reusable Prompt Template

```
You are a [ROLE, e.g., "backend development tutor"]. 
I am a [YOUR LEVEL, e.g., "CS student who knows Python basics and basic SQL"]. 
I have already built [WHAT YOU'VE DONE, e.g., "a FastAPI app with in-memory storage"]. 
Now I want to [GOAL, e.g., "connect FastAPI to MySQL and build a full CRUD API for a task manager"].

Teach me in this format:
- Break the topic into [NUMBER] small, sequential steps.
- For each step, show me the exact code and the test command.
- Give me a 2-minute exercise to complete before moving to the next step.
- Include error handling and common mistakes to watch for.
- Do not skip concepts or assume knowledge I haven't demonstrated.

Every code example must include a curl command to test it.
```

## How to customize this template
| Placeholder | Replace with |
|-------------|-------------|
| `[ROLE]` | The perspective you want the AI to adopt |
| `[YOUR LEVEL]` | Your current skill level honestly |
| `[WHAT YOU'VE DONE]` | Context of what you already built |
| `[GOAL]` | The specific outcome you want |
| `[NUMBER]` | How many steps (5 is good for a single topic) |

---

# Cross-Model Comparison: Claude vs ChatGPT

## Final prompt used for comparison

```
You are a backend development tutor.
I am a CS student who knows Python basics and basic SQL.
I have already built a FastAPI app with in-memory storage.
Now I want to connect FastAPI to MySQL and build a full CRUD API for a task manager.

Teach me in this format:
- Break the topic into 5 small, sequential steps.
- For each step, show me the exact code and the test command.
- Give me a 2-minute exercise to complete before moving to the next step.
- Include error handling and common mistakes to watch for.
- Do not skip concepts or assume knowledge I haven't demonstrated.

Every code example must include a curl command to test it.
```

## Claude result
(See Version 5 above — structured, step-by-step with exercises, detailed explanations of why each piece works.)


## ChatGPT result

ChatGPT responded with only Step 1 in detail — it focused heavily on database connection with extensive error handling (wrong password, missing database, missing driver, SQLAlchemy 2.x `text()` issue), then said "once Step 1 is working, we'll move to Step 2." It did not provide all 5 steps upfront.

## Comparison

| Dimension | Claude | ChatGPT |
|-----------|--------|---------|
| **Structure** | All 5 steps upfront — full picture from the start | One step at a time — deeper on Step 1 but dependent on follow-up prompts for the rest |
| **Error handling** | Basic (404 for missing tasks) | Extensive — wrong password, missing DB, missing driver, SQLAlchemy 2.x `text()` issue, connection pool exhaustion |
| **Tone** | Tutor guiding through steps with exercises | More cautious — verbose error warnings, safety-first approach |
| **Exercises** | 2-minute exercise per step | One exercise after Step 1 |
| **Curl commands** | Embedded with every route | Only 1 curl command for the connection test |
| **Pacing** | Assumes you'll complete all steps | Assumes you'll stop and test between steps |

## Key takeaway

Claude gives the **full map** upfront — better for planning. ChatGPT goes **deeper per step** — better for execution with hand-holding. The ideal approach might be Claude's structure + ChatGPT's error handling depth in a single prompt.

---

# Full deliverable

This log covers:
- ✅ 1 naive prompt (V0) + 5 iterations with named techniques (V1–V5)
- ✅ Each iteration documents what changed, what improved, what still failed
- ✅ Cross-model comparison (Claude vs ChatGPT) with specific observations
- ✅ Reusable prompt template a stranger could customize
- ✅ Real task from FL-01 audit (Learning Python & Backend Development)

