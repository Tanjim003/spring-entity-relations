# Media - Spring Boot Entity Relationships

A Spring Boot demo project for learning entity relationships and REST resource management.

## 🚀 Features
- Spring Boot 4.0
- H2 In-Memory Database
- JPA Entity Relationships
- REST API (to be implemented)

## 📊 Entity Relationships
- `SocialUser` ↔ `SocialProfile` (One-to-One)
- `SocialUser` ↔ `SocialPost` (One-Many)
- `SocialPost` ↔  `SocialUser` (Many-One)
- More entities to be added...

## 🛠️ Tech Stack
- Java
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven

## 🚦 Getting Started
1. Clone the repository
2. Run `mvn spring-boot:run`
3. Access H2 Console: `http://localhost:8080/h2-console`
4. JDBC URL: `jdbc:h2:mem:testdb`

## 📝 Learning Goals
- Master JPA entity relationships
- Practice REST resource design
- Understand Spring Data JPA repositories
