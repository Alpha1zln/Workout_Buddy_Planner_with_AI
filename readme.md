# 🚶 Workout Buddy Planner with AI

A full-stack AI-powered fitness planning application that recommends personalized workout activities based on the distance walked by the user. The system leverages a modern microservices architecture using Spring Boot, cloud technologies, AI integration, and secure authentication mechanisms.

## 📌 Project Overview

Workout Buddy Planner helps users track their physical activity and receive intelligent workout recommendations based on their walking and running distance. The application aims to encourage healthy habits by providing personalized suggestions and insights.
Users can enter their walking distance, and the system analyzes the data to recommend suitable workout plans.
Prepared project as part of learning AI + Spring Boot domain and IBM SKILLBUILD , EDUNET AND AICTE internship.

---

## ✨ Features

* Distance-based workout recommendations
* AI-powered fitness suggestions using Google Gemini
* Secure user authentication and authorization
* Microservices-based architecture
* RESTful APIs for communication
* Real-time event-driven processing with Kafka
* API Gateway for centralized routing
* Service Discovery using Eureka Server
* Cloud-ready architecture
* Responsive React frontend
* MongoDB and SQL database integration

---

## 🏗️ Architecture

The application follows a Microservices Architecture consisting of:

* API Gateway
* Eureka Service Registry
* Authentication Service
* Workout Recommendation Service
* AI Recommendation Service
* User Management Service
* React Frontend

Communication between services is handled through REST APIs and Apache Kafka events.

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* Spring Data JPA
* Spring AI
* Spring Cloud
* REST APIs
* Maven

### Security

* OAuth 2.0
* Keycloak
* JWT Authentication

### Databases

* MySQL / PostgreSQL (SQL Database)
* MongoDB

### Microservices & Messaging

* Eureka Server
* API Gateway
* Apache Kafka

### AI Integration

* Google Gemini AI

### Frontend

* React.js
* JavaScript
* HTML5
* CSS3

### Cloud & DevOps

* AWS
* Docker (Future Integration)

---

## 🔄 Workflow

1. User logs into the application.
2. User enters walking distance.
3. Request is routed through the API Gateway.
4. Workout Recommendation Service processes the input.
5. AI Service generates personalized fitness suggestions.
6. Results are displayed on the React dashboard.
7. Kafka handles asynchronous events and communication between services.

---

## 🚀 Future Enhancements

* Cycling distance tracking
* Speed of activities inclusion
* Combined workout analysis (Walking + Running + Cycling)
* Personalized weekly fitness plans
* Workout history and analytics
* Fitness goal tracking - weekly, monthly
* AI-generated health insights
* Wearable device integration


---

## 📂 Project Structure

```text
Workout_Buddy_Planner/
│
├── frontend/                # React Application
├── api-gateway/             # API Gateway Service
├── eureka-server/           # Service Discovery
├── auth-service/            # Keycloak/OAuth Integration
├── workout-service/         # Workout Recommendation Logic
├── ai-service/              # Gemini AI Integration
├── user-service/            # User Management
├── kafka-events/            # Event Processing
└── docs/                    # Documentation
```

---

## 🎯 Learning Objectives

This project demonstrates practical implementation of:

* Spring Boot Microservices
* Service Discovery with Eureka
* API Gateway Pattern
* OAuth2 and Keycloak Security
* Event-Driven Architecture using Kafka
* AI Integration with Spring AI
* React Frontend Development
* Database Integration (SQL + MongoDB)


---

## Op Imgs

#### Data Entered Img: 
![alt text](images/data_entered.png)

#### Recommendation Img:
![alt text](images/recommendation.png)
---

## 📜 Authors
This project is intended for educational and learning purposes.
Learned using utb educators - coding wallah, telusko, coding shuttle, embarkx, coding with durgesh, 28minutes udemy, code with harry, etc.
Further, learned about AI from utb, amazon sites, IBM skillbuild platform, Edunet lecs, udemy, coursera, etc.

****************************

