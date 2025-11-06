# Spring Boot Projects

A collection of Spring Boot applications and microservices.

## Overview

This repository contains Spring Boot projects demonstrating various features and best practices for building modern Java applications.

## Prerequisites

- Java 17 or higher
- Maven 3.6+ or Gradle 7.0+
- IDE (IntelliJ IDEA, Eclipse, or VS Code)

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/lectus-nirali-khalas/spring-boot-projects.git
cd spring-boot-projects
```

### Build and Run

#### Using Maven
```bash
./mvnw clean install
./mvnw spring-boot:run
```

#### Using Gradle
```bash
./gradlew build
./gradlew bootRun
```

## Project Structure

```
spring-boot-projects/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── Application.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   └── test/
│       └── java/
├── pom.xml (or build.gradle)
└── README.md
```

## Features

- 🚀 Spring Boot Starter
- 🔧 Auto-configuration
- 📊 Spring Boot Actuator for monitoring
- 🔒 Spring Security integration
- 💾 Spring Data JPA for database operations
- 🌐 RESTful API development
- ✅ Comprehensive testing with JUnit 5

## Configuration

The application can be configured using `application.properties` or `application.yml` files.

### Database Configuration
```properties
# H2 Database (default for development)
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.h2.console.enabled=true

# MySQL Configuration (production)
# spring.datasource.url=jdbc:mysql://localhost:3306/mydb
# spring.datasource.username=root
# spring.datasource.password=password
```

### Server Configuration
```properties
server.port=8080
server.servlet.context-path=/api
```

## API Endpoints

Once the application is running, you can access:

- **Application URL**: http://localhost:8080
- **H2 Console**: http://localhost:8080/h2-console (if enabled)
- **Actuator Health**: http://localhost:8080/actuator/health
- **API Documentation**: http://localhost:8080/swagger-ui.html (if Swagger is configured)

## Testing

Run tests using:

```bash
# Maven
./mvnw test

# Gradle
./gradlew test
```

## Docker Support

### Build Docker Image
```bash
docker build -t spring-boot-app .
```

### Run with Docker
```bash
docker run -p 8080:8080 spring-boot-app
```

### Docker Compose
```bash
docker-compose up
```

## Development

### Code Style
- Follow Java naming conventions
- Use proper indentation (4 spaces)
- Add meaningful comments
- Write unit tests for new features

### Branch Strategy
- `main` - Production ready code
- `develop` - Development branch
- `feature/*` - Feature branches
- `hotfix/*` - Hotfix branches

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Find process using port 8080
netstat -ano | findstr :8080
# Kill the process (Windows)
taskkill /PID <process_id> /F
```

#### Memory Issues
Increase JVM memory:
```bash
java -Xmx2048m -jar target/app.jar
```

## Useful Commands

```bash
# Generate project structure
mvn archetype:generate -DgroupId=com.example -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart

# Clean and package
mvn clean package

# Skip tests
mvn clean install -DskipTests

# Run with specific profile
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

## Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Boot Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [Spring Boot Starters](https://github.com/spring-projects/spring-boot/tree/main/spring-boot-project/spring-boot-starters)
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

- **Author**: Nirali Khalas
- **Email**: your.email@example.com
- **GitHub**: [@lectus-nirali-khalas](https://github.com/lectus-nirali-khalas)

---

**Happy Coding!** 🚀