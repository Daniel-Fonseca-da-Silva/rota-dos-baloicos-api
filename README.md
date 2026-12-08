# Rota dos Baloiços

A backend system focused on Portugal for discovering, mapping, and reviewing playground swings (baloiços). Swings are displayed on an interactive map powered by Mapbox, using their geographic coordinates (latitude and longitude).

## Features

- Search for swings by name, location, or proximity.
- List swings with pagination.
- View swing details on the map.
- Comment on swings.
- Rate swings with reviews.
- Upload photos of swings.
- Notifications for relevant activity, delivered through Kafka.

## Tech Stack

- **Language:** Kotlin
- **Framework:** Spring Boot
- **Persistence:** Spring Data JPA, PostgreSQL
- **Caching and rate limiting:** Redis
- **Messaging:** Apache Kafka (notification events)
- **API documentation:** Swagger (OpenAPI)
- **Map provider:** Mapbox
- **Edge and protection:** Cloudflare

## Architecture

The project follows a hexagonal architecture (ports and adapters). The domain and application logic have no dependency on Spring, JPA, Kafka, or Redis. Infrastructure concerns live in adapters that implement the ports defined by the application.

```
adapter/in   (REST controllers, Kafka consumers)
     |
application  (use cases, ports)
     |
domain       (entities, value objects, business rules)
     |
adapter/out  (JPA repositories, Redis, Kafka producers, storage)
```

## Data Model Notes

- Coordinates (latitude and longitude) are stored in PostgreSQL and indexed to make proximity and bounding-box searches efficient.
- Search queries are backed by database indexes, and frequently accessed results may be cached in Redis.

## Rate Limiting

Public endpoints are rate limited to protect the API from abuse. Counters are kept in Redis so limits apply consistently across instances. Cloudflare sits in front of the service for additional edge protection.

## Notifications

Domain events (for example, a new comment or review on a swing) are published to Kafka topics. Consumers handle notification delivery, which keeps the request path fast and decoupled from notification logic.

## Getting Started

### Prerequisites

- JDK 17 or newer
- Gradle or Maven, depending on the project setup
- Docker and Docker Compose (for PostgreSQL, Redis, and Kafka)
- A Mapbox access token

### Run the infrastructure

```bash
docker compose up -d
```

### Run the application

```bash
./gradlew bootRun
```

### API documentation

Once the application is running, the Swagger UI is available at:

```
http://localhost:8080/swagger-ui.html
```

## Configuration

Sensitive values are provided through environment variables, not committed to the repository.

| Variable | Description |
|---|---|
| `DB_URL` | PostgreSQL JDBC URL |
| `DB_USERNAME` | Database user |
| `DB_PASSWORD` | Database password |
| `REDIS_HOST` | Redis host |
| `KAFKA_BOOTSTRAP_SERVERS` | Kafka bootstrap servers |
| `MAPBOX_ACCESS_TOKEN` | Mapbox public or secret token |

## Roadmap

- Offline-friendly map tiles for low-connectivity areas.
- Moderation tools for photos and comments.
- Public dataset export.

## License

This project is proprietary and source-available. Use and running are allowed, but modification and redistribution of modified copies are not. See [LICENSE.txt](LICENSE.txt) for the full terms.
