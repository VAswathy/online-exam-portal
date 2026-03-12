# Online Exam Portal

A full-stack web application for managing online examinations.
The system allows administrators to create quizzes and manage categories, while users can register, log in, and attempt exams.

The application is built using **Spring Boot for the backend** and **Angular for the frontend**, with JWT-based authentication for secure access.

---

## Tech Stack

### Backend

* Java
* Spring Boot
* Spring Security
* JWT Authentication
* Maven
* MySQL

### Frontend

* Angular
* TypeScript
* HTML / CSS

### Tools

* Git & GitHub
* Maven
* npm

---

## Project Structure

```
online-exam-portal
 ├── exam-server   # Spring Boot backend
 │    ├── src/main/java
 │    ├── src/main/resources
 │    └── pom.xml
 │
 └── exam-front    # Angular frontend
      ├── src
      ├── angular.json
      ├── package.json
      └── tsconfig.json
```

---

## Features

* User registration and login
* JWT-based authentication
* Admin dashboard for quiz management
* Create and manage categories
* Add and manage questions
* Create quizzes
* Users can attempt quizzes
* Secure REST APIs

---

## Backend Architecture

The backend follows a **layered architecture**:

* **Controller Layer** – Handles HTTP requests
* **Service Layer** – Contains business logic
* **Repository Layer** – Handles database interaction
* **Security Layer** – JWT authentication and authorization

Key components:

```
controller/
service/
repo/
model/
config/
```

---

## Frontend Architecture

The Angular frontend communicates with the backend through REST APIs.

Main responsibilities:

* User authentication
* Quiz UI
* Admin dashboard
* Displaying quiz results

---

## How to Run the Project

### 1. Clone the Repository

```
git clone https://github.com/YOUR_USERNAME/online-exam-portal.git
cd online-exam-portal
```

---

### 2. Run Backend (Spring Boot)

```
cd exam-server
mvn spring-boot:run
```

Backend runs on:

```
http://localhost:8080
```

---

### 3. Run Frontend (Angular)

Install dependencies:

```
cd exam-front
npm install
```

Start the Angular server:

```
ng serve
```

Frontend runs on:

```
http://localhost:4200
```

---

## Future Improvements

* Add exam timer
* Improve UI/UX
* Add analytics for exam performance
* Deploy using Docker and cloud services
