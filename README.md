# Spring Boot Microservice Starter Kits

A comprehensive collection of developer templates and boilerplates for building scalable Spring Boot microservices.

## 📋 Overview

This repository contains ready-to-use starter kits that accelerate microservice development with:
- Pre-configured Spring Boot projects
- Common patterns and best practices
- Docker and Kubernetes support
- Database integrations
- Service discovery and load balancing
- Authentication and authorization
- Logging and monitoring
- API documentation

## 🚀 Available Templates

### 1. [Base Microservice Template](./templates/base-microservice)
A minimal Spring Boot microservice with essential configurations.
- Spring Boot 3.x
- Maven build
- Actuator for health checks
- Structured logging

### 2. [API Gateway Template](./templates/api-gateway)
Spring Cloud Gateway implementation for routing and filtering.
- Request routing
- Rate limiting
- Load balancing
- API documentation aggregation

### 3. [Authentication Service Template](./templates/auth-service)
Dedicated authentication and authorization microservice.
- JWT token generation and validation
- OAuth2 integration
- Role-based access control (RBAC)
- User management endpoints

### 4. [Database Microservice Template](./templates/database-microservice)
Microservice with JPA/Hibernate and database integration.
- PostgreSQL/MySQL support
- Hibernate ORM
- Database migrations (Flyway)
- Transaction management

### 5. [Event-Driven Microservice Template](./templates/event-driven-service)
Microservice with message queue integration.
- Apache Kafka support
- Event publishing and consuming
- Dead letter queue handling
- Message serialization

## 📁 Repository Structure

```
.
├── templates/
│   ├── base-microservice/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── database-microservice/
│   └── event-driven-service/
├── docker-compose/
├── kubernetes/
├── docs/
└── README.md
```

## 🛠️ Quick Start

### Using Base Microservice Template

1. Clone the base template:
```bash
cp -r templates/base-microservice my-new-service
cd my-new-service
```

2. Update project configuration:
```bash
# Edit pom.xml
mvn clean install
```

3. Run the service:
```bash
mvn spring-boot:run
```

## 📦 Technology Stack

- **Framework**: Spring Boot 3.x
- **Build Tool**: Maven
- **Database**: PostgreSQL/MySQL with Hibernate
- **Messaging**: Apache Kafka
- **API Gateway**: Spring Cloud Gateway
- **Service Discovery**: Eureka/Consul
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **Monitoring**: Micrometer + Prometheus

## 🔧 Features

- ✅ Pre-configured dependencies
- ✅ Docker support with Dockerfile and compose files
- ✅ Kubernetes deployment manifests
- ✅ Environment-based configuration
- ✅ Health checks and metrics
- ✅ Error handling and exception mapping
- ✅ Logging with SLF4J and Logback
- ✅ API documentation with SpringDoc OpenAPI
- ✅ Testing setup with JUnit 5 and Testcontainers

## 📚 Documentation

- [Setup Guide](./docs/SETUP.md)
- [Architecture Patterns](./docs/ARCHITECTURE.md)
- [Configuration Guide](./docs/CONFIGURATION.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)

## 🤝 Contributing

Contributions are welcome! Please submit pull requests with:
- Clear description of changes
- Updated documentation
- Test coverage where applicable

## 📄 License

MIT License - See LICENSE file for details

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Last Updated**: June 2026
