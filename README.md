<div align="center">

# 👥 Users OpenAPI & WireMock Demo

### A documented Spring Boot user API with contract-focused testing

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)](https://www.openapis.org/)
[![WireMock](https://img.shields.io/badge/WireMock-3-FF6600?style=flat-square)](https://wiremock.org/)

*A CRUD User API that combines OpenAPI documentation, an H2 database, and WireMock-based tests.*

[About](#-about) • [Features](#-features) • [Installation](#-installation-and-setup) • [API Documentation](#-api-documentation) • [Technology](#-technology-stack)

</div>

---

## 📖 About

This project demonstrates a clean and documented REST API for user management. It combines Spring Boot, an OpenAPI contract, an in-memory H2 database, Swagger UI, validation, and WireMock tests for endpoint behavior.

## ✨ Features

- 🔁 Complete user CRUD operations
- 📄 OpenAPI contract in YAML
- 🧭 Interactive Swagger UI
- ✅ Bean Validation and centralized error handling
- 🗄️ H2 in-memory database
- 🧪 WireMock test scenarios for success and error responses
- 🧱 Layered MVC, DTO, repository, and service patterns

## 🚀 Installation and Setup

### ✅ Prerequisites

- JDK 17
- Maven 3.6+

### ⚙️ Initial Setup

```bash
git clone https://github.com/jguerradasilva/users-openapi-wiremock-demo.git
cd users-openapi-wiremock-demo
./mvnw spring-boot:run
```

On Windows:

```powershell
.mvnw.cmd spring-boot:run
```

## 📚 API Documentation

| Resource | URL |
|---|---|
| Swagger UI | [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) |
| OpenAPI JSON | [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs) |
| H2 Console | [http://localhost:8080/h2-console](http://localhost:8080/h2-console) |
| OpenAPI YAML | [docs/openapi.yaml](docs/openapi.yaml) |

For the H2 console, use `jdbc:h2:mem:testdb`, username `sa`, and leave the password blank.

## 🧪 Testing

```bash
mvn test
mvn test -Dtest=WireMockUsersApiTest
mvn test -Dtest=WireMockUsersApiTest#testGetAllUsers
```

The WireMock suite covers listing, retrieving, creating, updating, deleting, and error scenarios for users.

## 📁 Project Structure

```text
users-openapi-wiremock-demo/
├── docs/
│   ├── openapi.yaml
│   └── WIREMOCK-SCREENSHOTS.md
├── src/
│   ├── main/
│   └── test/
├── pom.xml
└── README.md
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java 17 | Application language |
| Spring Boot 3.2 | REST application framework |
| Spring Web and Data JPA | Web and persistence layers |
| H2 | In-memory database |
| SpringDoc OpenAPI | API documentation |
| WireMock | HTTP contract testing |
| JUnit 5 | Test framework |
| Maven | Build and dependency management |

## 📚 Documentation and Resources

- [Spring Boot](https://spring.io/projects/spring-boot)
- [OpenAPI Specification](https://swagger.io/specification/)
- [WireMock Documentation](https://wiremock.org/docs/)

## 🤝 Contributing

Contributions are welcome. Please keep the OpenAPI contract, implementation, and tests aligned.

## 📄 License

No license has been specified yet. All rights are reserved unless the repository owner adds a license file.

## 👤 Author

**Developed by:** [@jguerradasilva](https://github.com/jguerradasilva)

- LinkedIn: [jguerradasilva](https://www.linkedin.com/in/jguerradasilva/)
- GitHub: [@jguerradasilva](https://github.com/jguerradasilva)

## 📊 Project Status

![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)
![API](https://img.shields.io/badge/API-OpenAPI-6BA539?style=flat-square)

<div align="center">

### ⭐ If this project was useful, consider giving it a star!

**Version:** Current | **Last Update:** December 2026

</div>