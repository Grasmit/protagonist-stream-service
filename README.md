# Protagonist Stream Service

A Spring Boot microservice that demonstrates event-driven architecture using Apache Kafka and MongoDB for managing TV show protagonist data.

## Overview

This service implements a complete event streaming pipeline that:
- **Publishes** protagonist events to Kafka topics via REST API
- **Consumes** events from Kafka in real-time
- **Persists** protagonist data to MongoDB for long-term storage
- **Retrieves** stored protagonist information via REST endpoints

## Architecture

```
REST API → Kafka Producer → Kafka Topic → Kafka Consumer → MongoDB
```

## Technologies Used

- **Spring Boot 2.4.5** - Core framework
- **Apache Kafka** - Event streaming platform
- **MongoDB** - NoSQL database for data persistence
- **Spring Kafka** - Kafka integration
- **Spring Data MongoDB** - MongoDB integration
- **Docker Compose** - Local development environment

## Data Model

The service manages `Protagonist` entities with the following attributes:
- `characterName` - Name of the character
- `showName` - TV show name
- `power` - Character's special abilities
- `isStillOnAir` - Whether the show is currently airing

## Quick Start

### Prerequisites
- Java 8+
- Docker and Docker Compose
- Maven

### Setup Infrastructure

Start the required services (Kafka, Zookeeper, MongoDB) using Docker Compose:

```bash
docker-compose up -d
```

### Run the Application

```bash
mvn spring-boot:run
```

The service will start on `http://localhost:8080`

## API Endpoints

### 1. Publish Protagonist Event
**POST** `http://localhost:8080/kafka/publish`

**Request Body:**
```json
{
  "characterName": "Walter White",
  "showName": "Breaking Bad",
  "power": "Chemistry expertise",
  "isStillOnAir": false
}
```

### 2. Retrieve All Protagonists
**GET** `http://localhost:8080/kafka/all/events`

**Response:**
```json
[
  {
    "id": "507f1f77bcf86cd799439011",
    "characterName": "Walter White",
    "showName": "Breaking Bad",
    "power": "Chemistry expertise",
    "isStillOnAir": false,
    "createdDate": "2023-03-15T10:30:00Z"
  }
]
```

## Configuration

The application uses the following default configurations:
- **Kafka Bootstrap Servers**: `localhost:9092`
- **MongoDB URI**: `mongodb://localhost:27017/kafka-service`
- **Kafka Consumer Group**: `group_id`

Configuration can be customized in `src/main/resources/application.yml`

## Development

### Project Structure
```
src/main/java/com/upanshu/service/
├── controller/     # REST API controllers
├── producer/       # Kafka message producers
├── consumer/       # Kafka message consumers
├── dao/           # Data access objects
├── repository/    # MongoDB repositories
├── event/         # Event models and DTOs
└── processor/     # Event mapping and processing
```

## Docker Services

The `docker-compose.yaml` includes:
- **Zookeeper** - Kafka coordination service
- **Kafka** - Message broker
- **MongoDB** - Document database

## License

This project is for educational and demonstration purposes.

