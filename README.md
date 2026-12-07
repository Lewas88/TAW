# 🎬 TAW: Movie Database Web App

A TMDB-inspired web application for browsing and managing a movie catalogue, built by a team of five for the *Web Application Technologies* (TAW) course at the University of Málaga.

## ✨ Features

- **Movie catalogue:** featured recommendations, movies grouped by genre, search and filters.
- **Movie details:** cast, crew, genres and user reviews.
- **Actors and crew:** full CRUD for actors, crew members and their roles in each movie.
- **Users and roles:** sign up, log in and log out, with *Admin* and *User* roles and hashed passwords.
- **Statistics:** an analyst view with statistics about the catalogue.

## 🧰 Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.4 (Web, Data JPA), Lombok |
| Views | JSP + JSTL, Bootstrap 5 |
| Database | MySQL 8, Hibernate |
| Build | Maven |

The code follows an MVC structure: `controller/` (Spring MVC controllers), `dao/` (Spring Data repositories), `entity/` (JPA entities) and `WEB-INF/view/` (JSP views).

## 🙋 My contribution

- User **sign up and log in**, with session handling and password hashing.
- **Actor management:** the first CRUD of the project, used as the template for the rest.
- The shared **header**, **search** across sections and the move to **Bootstrap**.

## ⚡ Getting started

**Requirements:** Java 17+ and MySQL 8.

1. Create the database and a local user, then load the schema and sample data:
   ```sql
   CREATE USER 'taw'@'localhost' IDENTIFIED BY 'taw';
   GRANT ALL PRIVILEGES ON taw.* TO 'taw'@'localhost';
   ```
   ```bash
   mysql -u taw -p < Script_TMDB_0.sql
   ```
2. Run the app:
   ```bash
   cd proyectoTAW
   ./mvnw spring-boot:run
   ```
3. Open http://localhost:8080

## 👥 Team

Built with [@Dalibex](https://github.com/Dalibex), [@David-Vilaseca](https://github.com/David-Vilaseca), [@Bfdiego](https://github.com/Bfdiego) and [@EnriqueSilveiraGarcia](https://github.com/EnriqueSilveiraGarcia).
