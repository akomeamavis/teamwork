# TeamFlow

TeamFlow is a project and task collaboration app. The frontend is built with React and Vite; the backend is a Django REST Framework API.

## Features

- Register, log in, and log out
- Create and manage projects, and invite members
- Create, assign, and update project tasks
- View your tasks across projects
- Add comments to tasks

## Project structure

```text
backend/                 Django REST API
  requirements.txt       Python dependencies
  manage.py              Django management commands
  teamflow/              Django project settings and URL configuration
  api/                   Project, task, and comment API
  auth/                  Registration and authentication API
frontend/
  teamflow/              React and Vite application
```

## Requirements

- Python 3.12 or newer
- Node.js and npm

## Run locally

Open two terminals from the repository root: one for the backend and one for the frontend.

### 1. Set up and start the backend

The backend uses Python packages, not npm packages. In PowerShell:

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`. The project uses SQLite by default for local development. If PowerShell blocks virtual-environment activation, see [Python's execution policy guidance](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/set-executionpolicy).

On macOS or Linux, use the equivalent activation command:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### 2. Install and start the frontend

In a second terminal, from the repository root:

```powershell
cd frontend\teamflow
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`). The frontend connects to the local API at `http://127.0.0.1:8000` by default.

To point the frontend at a different backend, create `frontend/teamflow/.env.local`:

```dotenv
VITE_API_BASE_URL=https://your-backend.example.com
```

Restart the Vite development server after changing environment variables.

## Useful commands

Run these from their respective directories:

| Directory | Command | Purpose |
| --- | --- | --- |
| `backend` | `python manage.py test` | Run backend tests |
| `backend` | `python manage.py createsuperuser` | Create a Django admin account |
| `backend` | `python manage.py migrate` | Apply database migrations |
| `frontend/teamflow` | `npm run lint` | Lint the frontend |
| `frontend/teamflow` | `npm run build` | Create a production frontend build in `dist/` |

## API routes

- Authentication: `/auth/register/`, `/auth/login/`, `/auth/logout/`
- Projects and project members: `/api/projects/`
- Tasks: `/api/projects/<project-code>/tasks/`
- Your tasks: `/api/my-tasks/`
- Task comments: `/api/projects/<project-code>/tasks/<task-code>/comments/`

Most API endpoints require authentication. The frontend stores the returned token and sends it with API requests.

## Production configuration

The backend can use SQLite locally or PostgreSQL when configured with `DATABASE_URL`. Set a strong `SECRET_KEY`, `DEBUG=False`, and appropriate `ALLOWED_HOSTS` in the deployment environment. Set `VITE_API_BASE_URL` to the deployed API URL when building the frontend for production.
