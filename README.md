# Running Postgres on Docker Compose with Virtual Environment Setup

This guide walks you through setting up postgres on docker by installing dependencies, and running `docker-compose up` on Windows.

---

## 📦 Prerequisites
Before you begin, ensure you have the following installed:
- [Python 3.8+](https://www.python.org/downloads/windows/)
- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/download/win) (optional, for cloning repositories)

---

## 🛠️ Setup Instructions

### 1. Clone the Repository
If you have not already cloned the project repository:
```powershell
git clone hhttps://github.com/Ay00la/postgres-setup.git
cd postgres-setup
```

### 2. Create a Python Virtual Environment
If you have not already cloned the project repository:
```powershell
python -m venv venv
```

### 3. Create a Python Virtual Environment
If you have not already cloned the project repository:
```powershell
env\Scripts\Activate
```

### 5. Run Docker Compose
Now start your Docker containers using:
```powershell
docker compose up
```