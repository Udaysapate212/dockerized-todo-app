# Dockerized Todo App - React & Django

A full-stack Todo application built with **React** frontend and **Django REST Framework** backend, fully containerized with **Docker**.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## Project Overview

This is my **first Docker project** as part of my DevOps learning journey with **Train With Shubham**. The project demonstrates:

- Building a full-stack web application
- Containerizing applications using Docker
- Using Docker Compose for multi-container orchestration
- REST API development with Django REST Framework
- Frontend development with React.js

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React.js |
| **Backend** | Django 3.0 + Django REST Framework |
| **Database** | SQLite3 |
| **Containerization** | Docker & Docker Compose |
| **Language** | Python 3.9, JavaScript |

---

## Project Structure

```
├── api/                    # Django REST API app
│   ├── models.py           # Task model
│   ├── views.py            # API endpoints
│   ├── serializers.py      # DRF serializers
│   └── urls.py             # API routes
├── frontend/               # React frontend
│   ├── src/                # React source code
│   ├── build/              # Production build
│   └── public/             # Static assets
├── todo_drf/               # Django project settings
├── tests/                  # Test files
├── Dockerfile              # Docker image configuration
├── docker-compose.yaml     # Docker Compose configuration
├── requirements.txt        # Python dependencies
└── manage.py               # Django management script
```

---

## Getting Started

### Prerequisites

- Docker installed on your machine
- Docker Compose installed

### Run with Docker Compose

```bash
# Clone the repository
git clone https://github.com/Udaysapate212/dockerized-todo-app.git
cd dockerized-todo-app

# Build and run the containers
docker-compose up -d

# Stop the containers
docker-compose down
```

### Access the Application

| Service | URL |
|---------|-----|
| Backend API | http://localhost:8000 |
| API Overview | http://localhost:8000/api/ |

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/` | API Overview |
| GET | `/api/task-list/` | List all tasks |
| GET | `/api/task-detail/<id>/` | Get single task |
| POST | `/api/task-create/` | Create new task |
| PUT | `/api/task-update/<id>/` | Update a task |
| DELETE | `/api/task-delete/<id>/` | Delete a task |

---

## Docker Commands

```bash
# Build the Docker image
docker build -t todo-app .

# Run the container
docker run -p 8001:8001 todo-app

# Using Docker Compose
docker-compose up -d      # Start in detached mode
docker-compose down       # Stop containers
docker-compose logs       # View logs
docker-compose ps         # List running containers
```

---

## My DevOps Journey

This project is part of my DevOps learning journey. Here's my roadmap:

### Completed
- [x] **Docker Fundamentals** - Containerization basics
- [x] **Docker Compose** - Multi-container applications
- [x] **Project 1** - Dockerized React-Django Todo App *(This Project)*

### Currently Learning
- [ ] CI/CD Pipelines (Jenkins/GitHub Actions)
- [ ] Kubernetes Basics
- [ ] Infrastructure as Code (Terraform)

### Future Goals
- [ ] AWS/Cloud Services
- [ ] Monitoring & Logging (Prometheus, Grafana)
- [ ] Kubernetes Advanced Concepts
- [ ] GitOps with ArgoCD

---

## Acknowledgements

- **Train With Shubham** - For the amazing DevOps training
- **Docker Documentation** - For comprehensive guides
- **Django REST Framework** - For excellent API documentation

---

## License

This project is open source and available for learning purposes.

---

## Connect With Me

Feel free to connect and share your DevOps journey!

⭐ If you found this project helpful, please give it a star!

---

*Happy Learning! 🚀*
