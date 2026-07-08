# 🏋️ Fitness AI - Microservices Application

## 📖 Project Overview

Fitness AI is a Java Spring Boot Microservices-based application that enables users to track fitness activities and receive AI-powered health and workout recommendations. The application is designed using a scalable microservices architecture with centralized configuration, service discovery, asynchronous messaging, and RESTful APIs.

This project demonstrates enterprise-level backend development practices using Spring Boot, Spring Cloud, RabbitMQ, MongoDB, and AI integration.

---

## 🚀 Features

* User Registration and Management
* Activity Tracking
* AI-Based Fitness Recommendations
* RESTful APIs
* Service Discovery using Eureka
* Centralized Configuration using Config Server
* Inter-service Communication
* RabbitMQ Message Queue Integration
* MongoDB Database Integration
* Microservices Architecture
* Scalable and Modular Design

---

## 🏗️ Microservices

### 1. User Service

Responsible for:

* User Registration
* User Information Management
* User Validation
* User APIs

---

### 2. Activity Service

Responsible for:

* Record User Activities
* Track Workouts
* Store Activity History
* Publish Activity Events
* Communicate with AI Service

---

### 3. AI Service

Responsible for:

* Process User Activities
* Generate Personalized Recommendations
* Store AI Recommendations
* Integrate with Gemini AI

---

### 4. Config Server

Responsible for:

* Centralized Configuration Management
* Externalized Configuration
* Environment-specific Properties

---

### 5. Eureka Server

Responsible for:

* Service Registration
* Service Discovery
* Load Balancing Support

---

## ⚙️ Technology Stack

### Backend

* Java 17
* Spring Boot
* Spring Cloud
* Spring MVC
* Spring Data MongoDB
* REST APIs

### Microservices

* Eureka Server
* Spring Cloud Config
* WebClient

### Messaging

* RabbitMQ

### Database

* MongoDB

### Build Tool

* Maven

### IDE

* IntelliJ IDEA

### Version Control

* Git
* GitHub

---

## 📂 Project Structure

```text
fitness-microservice
│
├── activityservice
├── aiservice
├── configserver
├── eureka
├── userservice
└── README.md
```

---

## 🔄 Microservice Flow

```text
                    +------------------+
                    | Config Server    |
                    +--------+---------+
                             |
                             |
                    +--------v---------+
                    | Eureka Server    |
                    +--------+---------+
                             |
        ---------------------------------------------
        |                    |                      |
        |                    |                      |
+-------v------+     +--------v-------+     +-------v------+
| User Service | --> | Activity       | --> | AI Service   |
|              |     | Service        |     |              |
+--------------+     +----------------+     +--------------+
                              |
                              |
                        RabbitMQ Queue
```

---

## ▶️ Running the Application

Start the services in the following order:

1. Config Server
2. Eureka Server
3. User Service
4. Activity Service
5. AI Service

---

## 📡 REST APIs

### User Service

* Register User
* Get User Details

### Activity Service

* Add Activity
* View Activities

### AI Service

* Generate Recommendation
* Get Recommendation History

---

## 📌 Future Enhancements

* JWT Authentication
* Spring Security
* API Gateway
* Docker Support
* Kubernetes Deployment
* CI/CD Pipeline
* Unit & Integration Testing
* Monitoring using Prometheus and Grafana
* Cloud Deployment (AWS/Azure)

---

## 👨‍💻 Author

**Seelam Ravindranadh**

Java Full Stack Developer

### Skills

* Java
* Spring Boot
* Microservices
* REST APIs
* ReactJS
* MongoDB
* RabbitMQ
* Git
* GitHub
* Maven


