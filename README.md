# ToDo App with Gemini
 
A full-stack to-do web app built with **FastAPI**. Each user has their own task list, and when a new task is added, **Google Gemini** turns the short note into a longer, more detailed description.
 
**Tech:** FastAPI · SQLAlchemy · Alembic · SQLite · JWT (python-jose) + bcrypt · Jinja2 templates · Bootstrap · LangChain + Google Gemini · Docker
 
## Features
 
- **User accounts** – registration and login; passwords hashed with bcrypt, sessions via JWT stored in a cookie.
- **Task CRUD** – create, edit, complete and delete tasks with a title, description and priority (1–5). Users only see and change their own tasks.
- **AI-written descriptions** – on create, the description is sent to Gemini through LangChain. The Markdown answer is converted to plain text (Markdown → HTML → BeautifulSoup) before it's saved.
- **Server-rendered UI** – Jinja2 pages for login, registration, the task list, and adding or editing a task.
- **Database migrations** – schema changes managed with Alembic (e.g. adding `phone_number` to users).
- **REST endpoints** – the same features are also available as JSON endpoints (see `/docs`).
 
## Project structure
 
```
main.py          FastAPI app, static files, routers
database.py      SQLAlchemy engine/session (SQLite)
models.py        User and ToDo tables
routers/
  auth.py        register, login, JWT creation and validation
  todo.py        task pages + CRUD endpoints + Gemini call
templates/       Jinja2 HTML pages
static/          CSS / JS (Bootstrap)
alembic/         migrations
```
 
## Running locally
 
The code uses package-relative imports (`from .models import …`), so the project folder has to be named `app`:
 
```bash
git clone https://github.com/Dilara263/ToDoAppWithGemini.git app
pip install -r app/requierements.txt
```
 
Create `app/.env` with your own Gemini key (from Google AI Studio):
 
```
GOOGLE_API_KEY=your_key_here
```
 
Start the server from the folder **above** `app`:
 
```bash
uvicorn app.main:app --reload
```
 
Open http://127.0.0.1:8000. Register an account, then add tasks. Interactive API docs are at `/docs`.
 
