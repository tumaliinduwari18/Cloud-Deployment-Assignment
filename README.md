# Cloud Enabled Deployment In Action with AWS
# Cloud-Deployment-Assignment-01

# 📘 Enterprise Cloud Architecture

## 🚀 Project Overview  
**Enterprise Cloud Architecture** is a microservices-based demo application designed for educational institutions.  
It demonstrates modern **microservices patterns** such as service separation, independent data stores, file/media handling service, developer-friendly local setup, and deployment-ready configurations for **multi-cloud platforms (AWS & GCP)**.

---

## 👩‍🎓 Student Details  
- **Name**: H.G.Tumali Induwari Nethsara 
- **Student Registration Number**: 2301682080  
- **Email**: tumaliinduwari@gmail.com  

---

## 🔑 Key Services  

- **Course Service** — Spring Boot + MySQL (**Port 8081**)  
- **Student Service** — Spring Boot + MongoDB (**Port 8082**)  
- **Media Service** — Spring Boot (file uploads) (**Port 8083**)  
- **Frontend** — React + TypeScript (Vite + Material-UI) (**Port 5173**)  

🎥 **Demo Video**: *Watch Project*  

---

## 🧰 Technology Stack  

- **Backend**: Spring Boot 3.5.5, Java 21, Maven  
- **Frontend**: React 18, TypeScript, Vite, Material-UI  
- **Datastores**: MySQL (relational), MongoDB (document)  
- **Cloud**: AWS & GCP ready configuration  
- **Build & Run**: Maven, npm/yarn, optional Docker  

---

## ⚙️ Prerequisites  

Ensure you have the following installed:  
- Java 21 (JDK 21)  
- Node.js 18+  
- Maven 3.8+  
- MySQL server  
- MongoDB  
- (Optional) Docker & Docker Compose  

---

## 📝 Quick Start (One-Minute Copy-Paste)  

```bash
# Clone repository
git clone https://github.com/tumaliinduwari18/Cloud-Deployment-Assignment.git
cd Cloud-Deployment-Assignment

# Build backend services
mvn clean install -DskipTests

# Start services
cd course-service && mvn spring-boot:run
cd ../student-service && mvn spring-boot:run
cd ../media-service && mvn spring-boot:run

# Start frontend
cd ../frontend-app
npm install && npm run dev
```

## Screenshort


![WhatsApp Image 2025-09-21 at 20 15 26_b188fda3](https://github.com/user-attachments/assets/3fd66293-0949-40e2-a107-ce0fddbd5130)

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/99042689-efea-4d1f-9c1b-621bb028e90f" />

![WhatsApp Image 2025-09-21 at 20 15 42_6dc40792](https://github.com/user-attachments/assets/02269020-2750-40f1-8556-4fddb93c088c)

![WhatsApp Image 2025-09-21 at 20 15 56_1b0d7231](https://github.com/user-attachments/assets/be35ee26-5c93-448c-9d59-d3b0c19622e0)

### Screen Video


## 💜License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact

For inquiries or collaboration:
- **Author:** [Sachini Apsara](https://github.com/ApsaraWitharana)
  
<div align="center">
    © 2025 All Rights Reserved, Designed By Sachini Apsara
</div>

⭐ **Feel free to contribute, star the repo, and explore more!**

This repository contains four projects:

- course-service (Spring Boot + MySQL)
- student-service (Spring Boot + MongoDB)
- media-service (Spring Boot + Local file storage, can be extended to S3/MinIO)
- frontend-app (React + TypeScript)

## Backend Services

### 1. course-service
- Entity: Course(id, name, duration)
- Endpoints:
  - GET /courses
  - GET /courses/{id}
  - POST /courses
  - DELETE /courses/{id}
- Default port: 8081
- Configure MySQL settings

### 2. student-service
- Document: Student(registrationNumber, fullName, address, contact, email)
- Endpoints:
  - GET /students
  - GET /students/{id}
  - POST /students
  - DELETE /students/{id}
- Default port: 8082
- Configure MongoDB settings

### 3. media-service
- Resource: files
- Endpoints:
  - POST /files (multipart/form-data: file)
  - GET /files (list)
  - GET /files/{id} (fetch)
  - DELETE /files/{id} (delete)
- Default port: 8083
- Uses local disk storage at `./data/media` by default (override with env var `MEDIA_STORAGE_DIR`).

## Frontend (frontend-app)
- React + TypeScript + MUI + Axios + Vite app with 3 sections: Courses, Students, Media
- Scripts:
  - npm run dev (Vite dev server)
  - npm run build (TypeScript build + Vite build)
  - npm run preview (Preview built app)

## Build

- Backend: run `mvn -q -e -DskipTests package` at repo root to build services.
- Frontend: run `npm install` then `npm run dev` inside `frontend-app`.
