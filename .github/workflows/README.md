# Student Task Manager – DevOps Mini Project

## 1. Project Description
Student Task Manager is a web application developed using Python Flask. This project demonstrates an end-to-end DevOps pipeline using Git, GitHub, automated testing, Docker containerization, CI/CD, and monitoring.

## 2. Technologies Used
- Python
- Flask
- Git
- GitHub
- GitHub Actions
- Docker
- Pytest

## 3. Project Features
- Student Task Manager web application.
- Task management operations.
- Automated application testing.
- Docker-based containerization.
- Automated CI/CD workflow.
- Container monitoring.

## 4. DevOps Pipeline
1. Source Code Management – Git and GitHub.
2. Automated Build – GitHub Actions.
3. Automated Testing – Pytest.
4. Containerization – Docker.
5. CI/CD – GitHub Actions.
6. Monitoring – Docker Stats and Logs.

## 5. Run Locally

Install dependencies:

```bash
pip install flask pytest
```

Run the application:

```bash
python app.py
```

## 6. Run Using Docker

Build Docker image:

```bash
docker build -t student-task-manager .
```

Run Docker container:

```bash
docker run -d --name student-task-manager-container -p 5000:5000 student-task-manager
```

Open:

http://localhost:5000

## 7. Automated Testing

Run:

```bash
python -m pytest -v
```

## 8. Monitoring

Check running containers:

```bash
docker ps
```

Monitor CPU and memory:

```bash
docker stats student-task-manager-container
```

View application logs:

```bash
docker logs student-task-manager-container
```

## 9. Conclusion

This mini project demonstrates how DevOps practices automate software development, testing, containerization, and monitoring using modern tools.