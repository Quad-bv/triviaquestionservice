# Trivia Question Service

A Java 21 Spring Boot REST API built for the [Quad Solutions assignment](https://www.quad.team/assignment). It retrieves trivia questions from the [Open Trivia Database](https://opentdb.com/) and can check a submitted answer **without ever sending the correct answer to the client**.

Every question carries a signed `verificationToken`. A client sends the selected answer and that token back to `/checkanswers` and gets `{ "correct": true | false }`. The companion frontend is `triviafrontend`.

## Features

- `GET /questions`: 1 to 50 questions, optionally filtered by category, difficulty and type. Answers are shuffled on every request.
- `POST /checkanswers`: stateless answer verification with HMAC-SHA256 tokens.
- HTML entities from Open Trivia DB (`&quot;`, `&amp;`, ...) are decoded before the questions are returned.
- Provider failures are translated into clear HTTP errors (400, 404, 429, 502, 503) as RFC 9457 `ProblemDetail` JSON.
- Connect and read timeouts for calls to Open Trivia DB, so a slow provider cannot block request threads.
- Interactive API documentation with Swagger UI.
- Configurable CORS and every setting can be overridden with an environment variable.

## Tech stack

| Area | Choice |
|---|---|
| Language / build | Java 21, Maven (wrapper included) |
| Framework | Spring Boot 4.1 (Web MVC, Validation, Actuator) |
| Provider client | Spring declarative HTTP interface (`@HttpExchange`) on top of `RestClient` with the JDK HTTP client |
| API docs | springdoc-openapi 3.2 (Swagger UI) |
| Tests | JUnit 5, Mockito, Spring Test (`MockMvc`, `@WebMvcTest`, `@SpringBootTest`) |
| Delivery | Docker (multi-stage, non-root user), Docker Compose, GitHub Actions |

## Getting started

**Requirements:** Java 21. Maven is not needed, the wrapper (`mvnw`) downloads it.

```bash
export APP_HASH_SECRET="<a long random string>"
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
$env:APP_HASH_SECRET = "<a long random string>"
.\mvnw.cmd spring-boot:run
```

The service listens on `http://localhost:8080` and every endpoint is under `/api/v1`. Swagger UI is at <http://localhost:8080/api/v1/swagger-ui/index.html>.

> **Always set `APP_HASH_SECRET`.** If it is missing, the service falls back to the public value `development-only-secret`, and anyone can forge valid answer tokens against that instance. That fallback only exists to make local testing easy.

Start the app with `SPRING_PROFILES_ACTIVE=dev` to print a startup banner with the API and Swagger URLs.

## Commands

| Command | What it does |
|---|---|
| `./mvnw spring-boot:run` | Start the service. |
| `./mvnw clean test` | Run all tests. |
| `./mvnw clean package` | Build `target/*.jar` (this also runs the tests). |

## Configuration

Settings live in `src/main/resources/application.properties` and can be overridden with environment variables.

| Environment variable | Default | Description |
|---|---|---|
| `SPRING_APPLICATION_NAME` | `triviaquestionservice` | Application name. |
| `SERVER_PORT` | `8080` | HTTP port. |
| `SERVER_CONTEXT_PATH` | `/api/v1` | Base path for all endpoints. |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:*` | Allowed origins. By default any port on `localhost` is allowed. |
| `CORS_ALLOWED_METHODS` | `GET,POST,OPTIONS` | Allowed methods for cross-origin requests. |
| `CORS_ALLOWED_HEADERS` | `*` | Allowed request headers for cross-origin requests. |
| `SPRINGDOC_API_DOCS_PATH` | `/v3/api-docs` | OpenAPI JSON path. |
| `SPRINGDOC_SWAGGER_UI_PATH` | `/swagger-ui.html` | Swagger UI path. |
| `LOGGING_LEVEL_ROOT` | `INFO` | Root log level. |
| `LOGGING_LEVEL_APP` | `DEBUG` | Log level for `nl.bramv.triviaquestionservice`. |
| `TRIVIA_PROVIDER` | `opentriviadb` | Which questions provider to use. |
| `OPENTDB_PROVIDER_NAME` | `OpenTriviaDB` | Provider name used in logs and error messages. |
| `OPENTDB_BASE_URL` | `https://opentdb.com` | Open Trivia Database base URL. |
| `OPENTDB_CONNECT_TIMEOUT` | `2s` | Connect timeout for calls to Open Trivia Database. |
| `OPENTDB_READ_TIMEOUT` | `5s` | Read timeout for calls to Open Trivia Database. |
| `VERIFICATION_TYPE` | `hashVerification` | Answer verification strategy. |
| `APP_HASH_SECRET` | `development-only-secret` | Secret used to sign and verify answer tokens. **Always set your own.** |

> **CORS:** for a deployed app, set `CORS_ALLOWED_ORIGINS` to the exact origin(s) of your frontend, preferably over HTTPS. Do not leave the `localhost` default in production.

## Docker

```bash
docker build -t triviaquestionservice .
docker run --rm -p 8080:8080 \
  -e APP_HASH_SECRET="<a long random string>" \
  triviaquestionservice
```

Or with Docker Compose:

```bash
docker compose up --build
```

- The image builds the jar in one stage and runs it on a JRE in a second stage, as an unprivileged user.
- The secret is **not** stored in the image. Pass `APP_HASH_SECRET` when starting the container.
- Compose publishes `${SERVER_PORT:-8080}` and forwards the settings listed under `environment:` in `docker-compose.yaml`. To change a value, export it in your shell or put it in a `.env` file next to the compose file (and keep that file out of git). Settings that are not listed there, such as the `CORS_*` variables, keep their defaults until you add them under `environment:`.
- Tests are skipped inside the image build (`-DskipTests`) to keep it fast. They run in CI.
- Without `APP_HASH_SECRET`, compose also uses the public development secret. Set your own anywhere that is shared.

## API

All paths are relative to `/api/v1`.

### `GET /questions`

Returns trivia questions. The correct answer is **not** included.

| Parameter | Required | Description |
|---|---|---|
| `amount` | no (default `1`) | Number of questions, 1 to 50. |
| `category` | no | Open Trivia Database category ID (1 or higher). |
| `difficulty` | no | `EASY`, `MEDIUM` or `HARD`. |
| `type` | no | `MULTIPLE` or `BOOLEAN`. |
| `token` | no | Open Trivia Database session token. Passed through, but not yet managed by this service. |

```bash
curl "http://localhost:8080/api/v1/questions?amount=1&difficulty=EASY&type=MULTIPLE"
```

```json
[
  {
    "type": "MULTIPLE",
    "difficulty": "EASY",
    "category": "Geography",
    "question": "What is the capital of France?",
    "verificationToken": "…",
    "answers": ["Berlin", "Paris", "Madrid", "Rome"]
  }
]
```

### `POST /checkanswers`

```bash
curl -X POST "http://localhost:8080/api/v1/checkanswers" \
  -H "Content-Type: application/json" \
  -d '{"question":"What is the capital of France?","selectedAnswer":"Paris","verificationToken":"…"}'
```

```json
{ "correct": true }
```

All three fields are required. The `question` must be sent exactly as `/questions` returned it.

### Error responses

| Status | Meaning |
|---|---|
| `400` | Invalid or missing fields, or a value the provider rejected (for example an unknown category). |
| `404` | No questions found for the given filters. |
| `429` | Open Trivia Database rate limit reached. |
| `502` | Open Trivia Database returned an error or unusable data. |
| `503` | Open Trivia Database could not be reached, timed out or is unavailable. |

## How answer verification works

When a question is returned, the service computes `HMAC-SHA256(secret, question + "|" + correctAnswer)` and sends it as `verificationToken`. When an answer is submitted, it computes the same HMAC for the *submitted* answer and compares it with the supplied token using a constant-time comparison (`MessageDigest.isEqual`). The secret never leaves the server.

This keeps the API stateless: no database or session is needed, and any number of instances with the same secret can verify each other's tokens.

## Architecture

```mermaid
flowchart TD
    C[controller: HTTP and validation] --> S[service: QuestionsService, AnswerService]
    S --> P[IQuestionsProvider]
    S --> V[IAnswerVerificationService]
    P --> O[OpenTriviaDBProvider]
    O --> K[IOpenTriviaDBClient]
    K --> X[(opentdb.com)]
    E[exception handlers] -.-> C
```

```text
src/main/java/nl/bramv/triviaquestionservice/
  controller/             QuestionsController, AnswersController
  service/                QuestionsService, AnswerService
  service/helper/         IAnswerVerificationService, AnswerVerificationService (HMAC)
  service/mapping/        QuestionsResponseMapper (adds the token, shuffles the answers)
  service/provider/       IQuestionsProvider and its OpenTriviaDB implementation
      opentriviadb/         client, config, exception mapping, mapper, provider DTOs
  exception/              global handler, provider exceptions and handler, logging
  model/                  Request/response records and enums
  config/                 CORS
  startup/                Startup banner (dev profile only)
```

**Flow of `GET /questions`:** the controller validates the query parameters, `QuestionsService` asks the configured `IQuestionsProvider`, the provider calls Open Trivia DB through `IOpenTriviaDBClient` and maps the result, and `QuestionsResponseMapper` shuffles the answers and signs each question.

## SOLID in this project

| Principle | Where |
|---|---|
| **S**ingle responsibility | Controllers only handle HTTP. `QuestionsService` and `AnswerService` coordinate. `OpenTriviaDBQuestionMapper` maps data, `OpenTriviaDBExceptionMapper` translates failures, `ApplicationExceptionLogger` logs, `QuestionsResponseMapper` builds the response. |
| **O**pen/closed | The provider and the verification strategy are chosen by configuration (`@ConditionalOnProperty` on `questions.provider` and `verification.type`). A new provider or strategy is a new class, with no change to controllers or services. |
| **L**iskov substitution | `IQuestionsProvider` documents its contract: never return null or an empty list, return fully populated questions, and throw only `QuestionsProviderException` subtypes. Every implementation must keep it, so the service and handlers work with any of them. |
| **I**nterface segregation | Small interfaces: `IOpenTriviaDBClient` has one method, `IQuestionsProvider` has one, and `IAnswerVerificationService` has the two operations (generate, check) that the verification feature needs. |
| **D**ependency inversion | Services depend on `IQuestionsProvider` and `IAnswerVerificationService`, injected through constructors. The Open Trivia DB client is just an interface that Spring generates an implementation of (`HttpServiceProxyFactory`). |

## Testing

```bash
./mvnw clean test
```

| Layer | What is tested |
|---|---|
| Unit | Services, `QuestionsResponseMapper`, `OpenTriviaDBQuestionMapper`, `OpenTriviaDBExceptionMapper`, `OpenTriviaDBProvider`, `AnswerVerificationService`, exception handlers and logger. |
| Web layer (`@WebMvcTest`) | Request validation and status codes of both controllers. |
| Integration (`@SpringBootTest` + `MockMvc`) | The full application context for both endpoints. Only the Open Trivia DB client is mocked, so the tests run offline. |

CI (`.github/workflows/maven.yml`) runs `mvn -B package` on every push to `master` and `dev` and on pull requests.

## Known limitations and future improvements

- **Answers can be guessed.** Multiple choice questions have four options and booleans have two, so a client can try each one. Stateless verification cannot prevent that. The frontend uses this to show the correct answer after a mistake.
- **Tokens do not expire and can be replayed.** A token stays valid for as long as the secret stays the same.
- **Rotating the secret invalidates all previously issued tokens.**
- **Open Trivia DB session tokens are not managed.** The `token` parameter is passed through, so questions can repeat between requests.
- **No caching and no rate limiting of our own.** Every `/questions` call goes to Open Trivia DB, which has its own rate limit (reported as `429`).
- The HMAC input uses | as a separator. A length-prefixed encoding would remove any ambiguity if a question or answer contains |.