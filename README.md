# E-Malkhana Management System

## 1. Prerequisites
Make sure your MySQL Server is running.

## 2. How to Start the Project

You need to open **two separate terminal windows**.

### Terminal 1: Backend (Django)
Runs on: `http://127.0.0.1:8000/`

```bash
# 1. Go to the project folder
cd /Users/shanawaz/webteam

# 2. Activate the virtual environment
source venv/bin/activate

# 3. Go to backend folder
cd backend

# 4. Start the server
python manage.py runserver
```

### Terminal 2: Frontend (React)
Runs on: `http://localhost:5173/`

```bash
# 1. Go to the project folder
cd /Users/shanawaz/webteam

# 2. Go to frontend folder
cd frontend

# 3. Start the app
npm run dev
```

## 3. How to Stop the Project

To stop the servers, go to each terminal window and press:
**`Ctrl + C`**

## 4. Troubleshooting: "Port already in use"

If you try to start the backend and see `Error: That port is already in use`, it means the server didn't close properly last time.

**To fix this, run this command to kill the stuck process:**

```bash
# Allow permission if asked
lsof -ti :8000 | xargs kill -9
```

Then try `python manage.py runserver` again.
