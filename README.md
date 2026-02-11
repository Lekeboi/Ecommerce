Overview

This is a backend application for a simple E-commerce platform built using Spring Boot and MySQL.
It handles core functionalities like managing products, orders, and users, providing a clean, layered architecture for scalability and maintainability.
This project demonstrates REST API development, backend validation, and database design in a professional backend system.

Tech Stack

Java 17+
Spring Boot
Maven
MySQL
REST APIs
Layered Architecture (Controller → Service → Repository)
Validation (DTOs & Input Checks)
JPA and Hibernation

Features

User registration and authentication (login validation)
Product management (create, update, delete, list products)
Order creation and management
Stock and inventory management
Backend validation to prevent invalid data
Structured REST API endpoints
Layered architecture for scalability

Architecture

This project follows a Layered Architecture:
Controller → Service → Repository → Database

Controller Layer: Handles incoming HTTP requests and routes them to services
Service Layer: Contains business logic and data manipulation
Repository Layer: Handles database interactions with MySQL
This separation ensures clean code and easier maintenance.
