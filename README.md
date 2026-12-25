# Mohamed El Amrani

Backend / Full-Stack Developer focused on **Java, Spring Boot and modern web applications**, with a strong foundation in **C, C++ and systems programming** from 42 / 1337.

I enjoy building complete applications, REST APIs and low-level projects that require understanding what is happening under the framework.

## Education

- **Bac+3 — Diplôme des études supérieures en Génie Informatique**  
  **Sup'ISI — Institut Supérieur de Génie Informatique**, Tétouan, Morocco

- **Bachelor européen en Développement Informatique — FEDE**  

- **1337 Med — 42 Network / UM6P**  
  Tétouan, Morocco · project-based and peer-to-peer software engineering curriculum

## Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=000000)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)

**Systems, Infrastructure & Databases**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=000000)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

## Featured Projects

### [Vigil](https://github.com/ELamraniG/vigil)
Self-hosted observability platform built by a team of five for **ft_transcendence at 1337**. I developed the [backend API](https://github.com/ELamraniG/vigil/tree/develop/services/api) with **Java 21, Spring Boot, PostgreSQL and ClickHouse**.

- Built an alerting engine that evaluates thresholds and detects when a service stops sending telemetry.
- Streamed live logs, metrics and traces over Server-Sent Events and delivered alerts over WebSockets.
- Implemented JWT authentication, refresh token rotation, session management and rate limiting.
- Integrated our local AI service for incident analysis and follow-up questions.
- Sent alerts and analysis to Discord through webhooks.

### [SyndiCare](https://github.com/ELamraniG/syndicare)
Full-stack property-management application built with **Spring Boot + React**.

- JWT authentication and role-based authorization
- buildings and apartment management
- monthly charge generation and payment tracking
- PDF receipts
- helpdesk / incident system with image uploads
- documents, announcements and dashboards
- Spring Data JPA, Spring Security, MySQL / H2

### [WebServer in C++](https://github.com/ELamraniG/WebServer-in-CPP)
HTTP server written in **C++98** as a collaborative 42 project.

- event-driven architecture with `poll()`
- HTTP request parsing and response generation
- GET, POST and DELETE
- CGI execution
- file uploads
- configuration parsing
- multiple clients and server blocks
- timeout and resource management

### [Inception](https://github.com/ELamraniG/42-1337-inception)
System-administration and containerization project from the **42 / 1337 curriculum**, built with Docker and Docker Compose.

The project creates a complete multi-container infrastructure from custom Dockerfiles rather than relying on ready-made application images.

- **NGINX** as the only HTTPS entry point
- **TLS** configuration for secure access
- **WordPress + PHP-FPM** application container
- **MariaDB** database with initialization scripts
- custom **Docker bridge network** for isolated service communication
- persistent WordPress and MariaDB data using Docker volumes
- environment-based configuration and restart policies
- Makefile commands for building, starting, stopping, logging and resetting the infrastructure

Bonus services include:

- **Redis** for WordPress caching
- **Adminer** for database administration
- **FTP** access to the WordPress volume
- **Glances** monitoring dashboard
- an additional static website in its own container

This project gave me practical experience with container networking, Linux services, reverse proxy configuration, persistent storage, service dependencies and infrastructure debugging.

### [MiniShell](https://github.com/ELamraniG/MiniShell)
Unix shell written in **C** as a collaborative 42 project.

- command parsing and execution
- pipes and redirections
- heredocs
- environment-variable expansion
- signals
- built-in commands
- bonus support for `&&`, `||` and parentheses

### [OpticManager](https://github.com/ELamraniG/OpticManager-CRUD-APP-IN-PHP)
Web application for managing an optical office, built with **PHP, MySQL and Bootstrap**.

- clients and patients management
- products, categories and suppliers
- orders and sales
- consultations and prescriptions
- appointments
- stock management
- users and access management
- dashboard, statistics and global search
- notifications and stock alerts

This project helped me practice CRUD operations, relational database design, form handling and organizing a larger PHP application into multiple business modules.

### [Philosophers](https://github.com/ELamraniG/philosophers)
Concurrency project from the **42 / 1337 curriculum**, written in C.

- POSIX threads
- mutex synchronization
- death and timing monitoring
- race-condition prevention
- process-based bonus version
- semaphores
- resource cleanup

### [42 / 1337 C++ Modules](https://github.com/ELamraniG/42-1337-CPP)
CPP00 to CPP09, covering the progression from C++ basics to:

- object-oriented programming
- inheritance and polymorphism
- exceptions
- templates
- STL containers and algorithms
- Bitcoin Exchange, RPN and PmergeMe

### [cub3d](https://github.com/ELamraniG/cub3d)
Raycasting project inspired by early 3D games, developed as part of the 42 curriculum.

- raycasting and wall rendering
- map parsing
- player movement and camera rotation
- textures and minimap
- graphics programming and game-loop logic

## Other Projects

- [Little Lemon API](https://github.com/ELamraniG/Little-Lemon-META-API-PROJECT) — REST API built with Django REST Framework
- [AssoManager](https://github.com/ELamraniG/ASSOMANAGER-VB.NET-CRUD-APPLICATION) — VB.NET / Microsoft Access association-management desktop application

## Currently Focused On

- Java and Spring Boot
- REST API design
- Spring Security and JWT
- PostgreSQL / relational databases
- React
- Docker and backend infrastructure
- backend architecture
- building complete full-stack applications

---

I like learning both sides of software development: high-level application architecture and the lower-level systems concepts underneath it.
