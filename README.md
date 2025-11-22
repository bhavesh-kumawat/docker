# Docker Setup & Usage Guide

## 1. Update System Packages

```bash
sudo apt-get update
```

## 2. Install Docker

```bash
sudo apt-get install docker.io
```

---

## 3. Check if Docker Service is Running

```bash
sudo systemctl status docker
```

---

## 4. View All Docker Commands

```bash
docker
```

---

## 5. Check Running Containers

```bash
docker ps
```

### If you see **permission denied**:

1. Check current user:

```bash
whoami
```

2. Add user to Docker group and refresh session:

```bash
sudo usermod -aG docker $USER && newgrp docker
```

After this, `docker ps` should work without sudo.

---

## 6. Login to Docker Hub

```bash
docker login
```

---

# Docker Workflow

### Dockerfile → Docker Image → Docker Container

7. Build image from Dockerfile:

```bash
docker build -t your-image-name .
```

Run container from image:

```bash
docker run your-image-name
```
