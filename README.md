# Dockerized Node.js Application with NGINX Reverse Proxy

This project demonstrates how to **containerize a Node.js application** and expose it to the outside world using an **NGINX reverse proxy running in a separate Docker container**. The setup uses Docker's legacy `--link` option to enable communication between containers.

This repository is ideal for **DevOps learners**, **Docker beginners**, and as a **portfolio project** to showcase containerization and basic reverse proxy concepts.

---

## 🚀 Architecture Overview

```
Client (Browser)
      |
    Port 80
      |
   NGINX Container (Reverse Proxy)
      |
   Node.js Container (Port 3000)
```

* Only **NGINX** is exposed to the public
* Node.js app runs privately inside Docker
* NGINX forwards traffic using `proxy_pass`

---

## 🛠️ Tech Stack

* **Node.js**
* **Docker**
* **NGINX (Alpine)**
* **Git & GitHub**
* **AWS EC2 (optional for deployment)**

---

## 📂 Project Structure

```
.
├── app.js
├── package.json
├── Dockerfile
├── default.conf
├── .gitignore
└── README.md
```

---

## 📦 Node.js Application

The Node.js app runs on **port 3000** inside the container.

Example output:

```
Hello from Dockerized Node.js App
```

---

## 🐳 Dockerfile (Node App)

```dockerfile
FROM node:18-alpine

WORKDIR /nodeapp

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "app.js"]
```

---

## 🌐 NGINX Reverse Proxy Configuration

### `default.conf`

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://nodeapp:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> This file is mounted to `/etc/nginx/conf.d/default.conf` inside the NGINX container.

---

## ▶️ How to Run the Project

### 1️⃣ Build Node.js Image

```bash
docker build -t nodeimg .
```

---

### 2️⃣ Run Node.js Container

```bash
docker run -d \
  --name nodeapp \
  nodeimg
```

---

### 3️⃣ Run NGINX Reverse Proxy (using `--link`)

```bash
docker run -d \
  --name proxy \
  --link nodeapp:nodeapp \
  -p 80:80 \
  -v $(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro \
  nginx:alpine
```

---

## 🌍 Access the Application

Open your browser and visit:

```
http://<EC2_PUBLIC_IP>
```

You should see the Node.js application response.

---

## 🔍 Verification & Debugging

Check running containers:

```bash
docker ps
```

Check logs:

```bash
docker logs proxy
docker logs nodeapp
```

Test connectivity inside NGINX:

```bash
docker exec -it proxy sh
apk add curl
curl http://nodeapp:3000
```

---

## ⚠️ Important Notes

* Docker `--link` is **deprecated** but used here for learning purposes
* In production, use **Docker networks**, **Docker Compose**, or **Kubernetes services**
* Only NGINX should expose ports publicly

---

## 💡 Learning Outcomes

* Dockerizing a Node.js application
* Using NGINX as a reverse proxy
* Understanding container-to-container communication
* Debugging NGINX startup and config issues

---

## 📌 Future Enhancements

* Docker Compose setup
* HTTPS with Let's Encrypt
* Load balancing multiple Node.js containers
* CI/CD pipeline integration

---

## 👤 Author

**Rajiv Nakhawa**

* GitHub: [https://github.com/Rajiv1851](https://github.com/Rajiv1851)
* LinkedIn: *(add your profile link)*

---

⭐ If you found this project helpful, consider starring the repository!
