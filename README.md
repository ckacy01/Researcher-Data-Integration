# Researcher Data Integration

Spring Boot backend that automates the integration of researcher profiles and published articles from Google Scholar into a university's research database, using [SerpAPI](https://serpapi.com/).

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

## Problem

Tracking researchers and their publications by hand is slow and error-prone. Data goes stale, entries get duplicated, and the numbers used for faculty evaluations, funding decisions and institutional rankings are only as good as the last manual update.

## Solution

This service retrieves author profiles and article metadata from Google Scholar through SerpAPI and stores them in the institution's PostgreSQL database on demand, with validation and duplicate checks, so the data can be refreshed with a single API call instead of manual capture.

## Features

- **Author profile retrieval:** name, affiliations, citation count and h-index.
- **Article import:** publications with metadata (title, authors, date, abstract, link, keywords, citations).
- **Batch import:** import articles for several researchers in one request.
- **Duplicate prevention:** articles already stored are detected and not inserted again.
- **REST API:** simple endpoints to trigger imports and query stored data.
- **Error handling:** dedicated exceptions for API key problems, SerpAPI failures, missing authors, validation and database errors.
- **Transactions:** database writes run inside Spring transactions.

## Tech stack

| Area | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot |
| Database | PostgreSQL, JPA/Hibernate, HikariCP |
| HTTP client | Spring RestTemplate |
| JSON | Jackson |
| Build | Maven |
| External API | [SerpAPI](https://serpapi.com/) (Google Scholar) |

## Architecture

```
Client ──► REST Controller ──► Service layer ──► SerpAPI (Google Scholar)
                                   │
                                   └──► Repository (JPA) ──► PostgreSQL
```

The controller validates input and delegates to the services. The services call SerpAPI, map the response to entities and persist new records through the repository.

## Getting started

### Prerequisites

- Java 17+
- Maven 3.6+
- PostgreSQL 12+
- A SerpAPI account and API key

### 1. Clone the repository

```bash
git clone https://github.com/ckacy01/Researcher-Data-Integration.git
cd Researcher-Data-Integration
```

### 2. Create the database

```sql
CREATE DATABASE researcher_db;
```

### 3. Configure the application

Edit `src/main/resources/application.properties`. Keep secrets in environment variables, never in the repository:

```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/researcher_db
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA / Hibernate (ddl-auto=update is for development only)
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# SerpAPI
serpapi.key=${SERPAPI_KEY}
serpapi.base-url=https://serpapi.com/search
```

Then export the variables before running:

```bash
export DB_USER=your_username
export DB_PASSWORD=your_password
export SERPAPI_KEY=your_serpapi_key
```

### 4. Build and run

```bash
mvn clean install
mvn spring-boot:run
```

The API starts on `http://localhost:8080`.

## API reference

### `GET /api/article/articles`

Returns all articles stored in the database. **Response:** `200 OK`

```json
[
  {
    "id": "abc123",
    "title": "Example Paper Title",
    "authors": "Jane Doe, John Smith",
    "publicationDate": "2020-01-01",
    "abstractText": "This paper presents...",
    "link": "https://scholar.google.com/...",
    "keywords": "keyword1, keyword2",
    "citedBy": 120,
    "researcherName": "Jane Doe"
  }
]
```

### `POST /api/article/import`

Imports articles for the given researchers from Google Scholar. **Response:** `201 Created`

```json
{
  "researchers": ["Jane Doe", "John Smith"],
  "articlesPerResearcher": 3
}
```

```json
{
  "status": "success",
  "message": "Articles imported successfully",
  "totalResearchers": 2,
  "articlesPerResearcher": 3,
  "totalArticlesImported": 6,
  "articles": [ ... ]
}
```

Try it:

```bash
curl -X POST http://localhost:8080/api/article/import \
  -H "Content-Type: application/json" \
  -d '{"researchers": ["Jane Doe"], "articlesPerResearcher": 5}'
```

### `GET /api/author/{authorId}`

Returns an author's profile from Google Scholar. **Response:** `200 OK`

```json
{
  "name": "Jane Doe",
  "affiliations": "Example University",
  "citedBy": 1500,
  "hIndex": 20
}
```

## Validation rules

- The researchers list cannot be empty, and names cannot be null or blank.
- `articlesPerResearcher` must be between 1 and 20.
- The SerpAPI key must be configured before any request.

## Error handling

Exceptions are handled globally and returned with an appropriate HTTP status and message.

| Exception | Cause |
|---|---|
| `ApiKeyException` | Missing or invalid SerpAPI key |
| `AuthorNotFoundException` | Author not found in Google Scholar |
| `ExternalApiException` | Communication error with SerpAPI (including rate limits) |
| `DatabaseException` | Database operation failure |
| `ValidationException` | Invalid input parameters |

## Database schema

**`articles`**

| Column | Type | Description |
|---|---|---|
| `id` | VARCHAR(255) | Primary key (SerpAPI result ID) |
| `title` | VARCHAR(500) | Article title |
| `authors` | TEXT | Comma-separated authors |
| `publication_date` | DATE | Publication date |
| `abstract_text` | TEXT | Abstract or snippet |
| `link` | VARCHAR(500) | Article URL |
| `keywords` | VARCHAR(255) | Extracted keywords |
| `cited_by` | INTEGER | Citation count |
| `researcher_name` | VARCHAR(255) | Associated researcher |

## Project structure

```
src/main/java/org/technoready/researcherdataintegration/
├── config/       DatabaseConfiguration, ScholarApiConfiguration
├── controller/   ArticleController
├── dto/          ArticleResponseDTO, ImportRequestDTO, ImportResponseDTO
├── entity/       Article, Author
├── exception/    ApiKeyException, AuthorNotFoundException, DatabaseException,
│                 ExternalApiException, ValidationException
├── repository/   ArticleRepository
└── service/      ArticleService, AuthorService
```

## Logging

SLF4J with Logback: `INFO` for the operation flow, `DEBUG` for API calls, `WARN` for non-critical issues such as duplicates or missing data, and `ERROR` for failures with stack traces.

## Documentation

- [Technical report](docs/technical-report.pdf): Google Scholar and SerpAPI integration details.

## Author

**Jorge Avila**, Software Engineer · [LinkedIn](https://www.linkedin.com/in/jorgeavilacarrillo/) · [GitHub](https://github.com/ckacy01)

## License

MIT License. See the `LICENSE` file for details.
