# URL Shortener

A lightweight URL shortening service built using **Java, Spring Boot, and Redis**. It converts long URLs into short, unique links that can be easily shared and redirects users to the original destination when accessed.

## Features

- **URL Shortening:** Converts long URLs into short, unique identifiers.
- **URL Redirection:** Redirects users to the original URL using the generated short link.
- **URL Validation:** Validates URLs before processing them.
- **Redis Integration:** Uses Redis for storing and retrieving URL mappings.
- **Unique ID Generation:** Generates unique identifiers and converts them into short URL codes.

## Tech Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Spring Boot | Backend application framework |
| Redis | URL mapping storage |
| Gradle | Build and dependency management |
| REST API | Communication between clients and server |

## Project Structure

```text
URLShortener/
├── src/
│   └── main/
│       └── java/
│           └── ...
├── gradle/
├── gradlew
├── gradlew.bat
├── build.gradle
├── settings.gradle
└── README.md
```

### Core Components

- **IDConverter:** Generates IDs and converts them into short URL identifiers. It also supports retrieving the original ID from a short identifier.
- **URLValidator:** Validates URLs before they are processed.
- **URLController:** Exposes REST endpoints for shortening URLs and redirecting users.
- **URLRepository:** Handles Redis operations for storing and retrieving URL mappings.
- **URLConverterService:** Contains the core logic for URL shortening and URL retrieval.
- **URLShortenerApplication:** Entry point of the Spring Boot application.

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Java
- Redis
- Git

### 1. Clone the repository

```bash
git clone https://github.com/PSRajput3377/url-shortener.git
cd url-shortener
```

### 2. Start Redis

Make sure Redis is running locally:

```bash
redis-server
```

### 3. Build the project

Using the Gradle wrapper:

```bash
./gradlew build
```

### 4. Run the application

```bash
./gradlew bootRun
```

The application runs locally on:

```text
http://localhost:8080
```

## API Usage

### Shorten a URL

**Endpoint:**

```http
POST /shortener
```

**Content-Type:** `application/json`

**Request Body:**

```json
{
  "url": "https://www.example.com/some/very/long/url"
}
```

The service processes the URL and generates a shortened link.

### Redirect to Original URL

Access the generated short URL through your browser or an HTTP client to get redirected to its original destination.

## Future Improvements

- Add user authentication and personalized URL management.
- Introduce URL expiration and automatic cleanup.
- Add click tracking and URL analytics.
- Implement custom short URL aliases.
- Add unit and integration tests.

---

**Built with Java, Spring Boot, and Redis.**