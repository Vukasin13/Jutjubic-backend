# Jutjubić – Backend

Backend for **Jutjubić**, a YouTube-like video platform, built with **Spring Boot** as part of the *Internet Software Architectures (ISA)* course at the Faculty of Technical Sciences, Novi Sad.

## Features

- JWT authentication with email account activation and login attempt limiting
- Video upload with thumbnails, scheduled premieres and view tracking
- Async video transcoding with **FFmpeg** via **RabbitMQ**
- Comments (rate limited to 60 per hour), likes and user profiles
- Real-time **Watch Party** and live video chat over WebSockets (STOMP)
- Map of videos by location with tile-based clustering and caching
- Daily trending videos (ETL job) and nightly thumbnail compression
- Load balancing across two backend instances with **Nginx**
- Monitoring with Spring Actuator and Prometheus metrics
- Separate `upload-event-consumer` service that compares JSON and Protobuf messaging

## Tech Stack

Java 17 · Spring Boot 3 · Spring Security + JWT · Spring Data JPA · PostgreSQL · RabbitMQ · WebSocket · Ehcache · FFmpeg · Protobuf · Docker · Nginx

## Getting Started

The easiest way to run everything is with Docker:

```bash
git clone https://github.com/Vukasin13/Jutjubic-backend.git
cd Jutjubic-backend
docker compose up --build
```

| Service                  | URL                        |
|--------------------------|----------------------------|
| API (through Nginx)      | http://localhost:8080/api  |
| RabbitMQ management      | http://localhost:15673     |
| Upload event consumer    | http://localhost:8090      |
| PostgreSQL               | localhost:5433             |

### Running locally without Docker

Requires Java 17, PostgreSQL (database `jutjubic`), RabbitMQ and FFmpeg installed.

```bash
./mvnw spring-boot:run
```

## Authors

- **Vukašin** – [@Vukasin13](https://github.com/Vukasin13)
- **Pavle** – [@c4ps63](https://github.com/c4ps63)
- **Luka** – [@sanacev](https://github.com/stanacev)
