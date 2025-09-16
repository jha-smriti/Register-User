# User Management System

A comprehensive Spring Boot application for managing user registration and authentication.

## Features

- **User Registration**: Complete user registration with validation
- **User Search**: Advanced search functionality with pagination
- **RESTful APIs**: Well-documented REST endpoints
- **Database Integration**: MySQL database support with JPA
- **API Documentation**: Swagger UI integration
- **Health Monitoring**: Built-in health check endpoints
- **Modular Architecture**: Clean separation of concerns

## Technology Stack

- **Backend**: Spring Boot 2.1.8
- **Database**: MySQL with JPA/Hibernate
- **Documentation**: Swagger 2
- **Testing**: JUnit, Mockito
- **Build Tool**: Maven
- **Java Version**: 8+

## Project Structure

```
├── registration-dao/        # Data Access Layer
├── registration-model/      # Entity Models and DTOs
├── registration-service/    # Business Logic Layer
├── registration-web/        # Web Layer (Controllers)
├── docker-compose.yml       # Docker configuration
├── Dockerfile              # Container definition
└── pom.xml                 # Maven configuration
```

## Getting Started

### Prerequisites

- Java 8 or higher
- Maven 3.6+
- MySQL 5.7+
- Docker (optional)

### Running the Application

1. **Clone the repository**
   ```bash
   git clone https://github.com/jha-smriti/Register-User.git
   cd user-management-system
   ```

2. **Configure Database**
   - Update `application.properties` with your MySQL credentials
   - Create database schema

3. **Build and Run**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

4. **Using Docker**
   ```bash
   docker-compose up
   ```

### API Documentation

Once the application is running, visit:
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- API Docs: `http://localhost:8080/v2/api-docs`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/user/{userId}` | Get user by ID |
| GET | `/users` | Search users with pagination |
| GET | `/users/count` | Get total user count |
| GET | `/health` | Health check |
| POST | `/createuser` | Create new user |

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Smriti Jha** - *Initial work* - [GitHub Profile](https://github.com/jha-smriti)

## Acknowledgments

- Spring Boot community for excellent documentation
- Contributors who help improve this project