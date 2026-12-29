<div align='center' id='top'>
 
# Event & City REST API with OAuth2 Authentication
 
  ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
  ![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
  ![Spring Security](https://img.shields.io/badge/spring%20security-%236DB33F.svg?style=for-the-badge&logo=springsecurity&logoColor=white)
  ![Hibernate](https://img.shields.io/badge/hibernate-%2359666C.svg?style=for-the-badge&logo=hibernate&logoColor=white)
  ![H2](https://img.shields.io/badge/h2database-%23336791.svg?style=for-the-badge&logo=h2&logoColor=white)
  ![Maven](https://img.shields.io/badge/maven-%23C71A36.svg?style=for-the-badge&logo=apachemaven&logoColor=white)
  ![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)
 
</div>
 
A Spring Boot application built to practice **input validation, OAuth2/JWT authentication, and role-based authorization**. The API manages events and the cities where they take place, secured through a **custom OAuth2 password grant** and stateless JWT-based resource protection.
<br><br>
Anyone can list cities and events. Authenticated clients can register events, and administrators can also register cities. Invalid input is rejected with structured, field-level error messages.
 
---
 
## Table of Contents
- [Technologies](#technologies)
- [Architecture](#architecture)
- [Project Structure](#projectStructure)
- [Domain Model](#domainModel)
- [Authentication & Authorization](#authAndAuthz)
- [Endpoints](#endpoints)
- [Exception Handling](#exceptionHandling)
- [Validation Rules](#validationRules)
- [Seeding Data](#seedingData)
- [Running Locally](#runningLocally)
- [Running Tests](#runningTests)
 
---
 
<div id='technologies'/>
 
## Technologies
 
| Technology | Purpose |
|---|---|
| Java 25 | Programming language |
| Spring Boot 4.0.6 | Application framework |
| Spring Security / OAuth2 | Authentication and authorization |
| Spring Data JPA / Hibernate | Object-Relational Mapping |
| Bean Validation | Input validation |
| H2 Database | In-memory database (test profile) |
| Maven | Build and dependency management |
| JWT (Nimbus JOSE + JWT) | Stateless access tokens |
 
---
 
<div id='architecture'/>
 
## Architecture
 
The project follows a **layered architecture**:
 
- **controllers**: expose the REST endpoints, apply authorization rules and handle exceptions.
- **services**: contain the business logic and load users for authentication.
- **entities**: JPA entities (`City`, `Event`, `User`, `Role`).
- **dto**: objects that decouple the API contract from the persistence model.
- **repositories**: Spring Data JPA repositories.
- **projections**: `UserDetailsProjection`, used to load user credentials and roles.
- **config**: Authorization Server, Resource Server and custom password grant.
 
---
 
<div id='projectStructure'/>
 
## Project Structure
 
```
desafio-validacao-e-seguranca/
├── src/
│   ├── main/
│   │   ├── java/com/devsuperior/bds04/
│   │   │   ├── config/
│   │   │   │   ├── customgrant/
│   │   │   │   │   ├── CustomPasswordAuthenticationConverter.java
│   │   │   │   │   ├── CustomPasswordAuthenticationProvider.java
│   │   │   │   │   ├── CustomPasswordAuthenticationToken.java
│   │   │   │   │   └── CustomUserAuthorities.java
│   │   │   │   ├── AuthorizationServerConfig.java
│   │   │   │   └── ResourceServerConfig.java
│   │   │   ├── controllers/
│   │   │   │   ├── exceptions/
│   │   │   │   │   ├── FieldMessage.java
│   │   │   │   │   ├── ResourceExceptionHandler.java
│   │   │   │   │   ├── StandardError.java
│   │   │   │   │   └── ValidationError.java
│   │   │   │   ├── CityController.java
│   │   │   │   └── EventController.java
│   │   │   ├── dto/
│   │   │   │   ├── CityDTO.java
│   │   │   │   ├── EventDTO.java
│   │   │   │   ├── RoleDTO.java
│   │   │   │   ├── UserDTO.java
│   │   │   │   ├── UserInsertDTO.java
│   │   │   │   └── UserUpdateDTO.java
│   │   │   ├── entities/
│   │   │   │   ├── City.java
│   │   │   │   ├── Event.java
│   │   │   │   ├── Role.java
│   │   │   │   └── User.java
│   │   │   ├── projections/
│   │   │   │   └── UserDetailsProjection.java
│   │   │   ├── repositories/
│   │   │   │   ├── CityRepository.java
│   │   │   │   ├── EventRepository.java
│   │   │   │   ├── RoleRepository.java
│   │   │   │   └── UserRepository.java
│   │   │   ├── services/
│   │   │   │   ├── exceptions/
│   │   │   │   │   ├── DatabaseException.java
│   │   │   │   │   └── ResourceNotFoundException.java
│   │   │   │   ├── validation/
│   │   │   │   │   ├── UserInsertValid.java
│   │   │   │   │   ├── UserInsertValidator.java
│   │   │   │   │   ├── UserUpdateValid.java
│   │   │   │   │   └── UserUpdateValidator.java
│   │   │   │   ├── CityService.java
│   │   │   │   ├── EventService.java
│   │   │   │   └── UserService.java
│   │   │   └── Bds04Application.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-test.properties
│   │       └── import.sql
│   └── test/java/com/devsuperior/bds04/
│       ├── controllers/
│       │   ├── CityControllerIT.java
│       │   └── EventControllerIT.java
│       └── tests/
│           └── TokenUtil.java
└── .gitignore
```
 
---
 
<div id='domainModel'/>
 
## Domain Model
 
| Entity | Description |
|---|---|
| `City` | A city, identified by its `name`. |
| `Event` | An event with `name`, `date` and `url`, held in one `City`. |
| `User` | A registered user with `firstName`, `lastName`, `email` and BCrypt-hashed `password`. |
| `Role` | An authority granted to a user (`ROLE_CLIENT`, `ROLE_ADMIN`). Users and roles have a many-to-many relationship. |
 
---
 
<div id='authAndAuthz'/>
 
## Authentication & Authorization
 
The application acts as both **OAuth2 Authorization Server** and **Resource Server**, using RSA-signed JWT access tokens.
 
- **Obtaining a token**: send a `POST` to `/oauth2/token` with HTTP Basic authentication (client id and secret) and the parameters `grant_type=password`, `username` and `password`.
- **Token contents**: each JWT carries the `username` and `authorities` claims.
- **Roles**:
  - `ROLE_CLIENT`: can register events.
  - `ROLE_ADMIN`: can register events and cities.
 
---
 
<div id='endpoints'/>
 
## Endpoints
 
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/oauth2/token` | Client credentials | Obtain an access token |
| `GET` | `/cities` | Public | List cities sorted by name |
| `POST` | `/cities` | `ROLE_ADMIN` | Register a city |
| `GET` | `/events` | Public | List events |
| `POST` | `/events` | `ROLE_ADMIN`, `ROLE_CLIENT` | Register an event |
 
---
 
<div id='exceptionHandling'/>
 
## Exception Handling
 
Errors are handled globally by `ResourceExceptionHandler`:
 
| Scenario | HTTP Status | Exception |
|---|---|---|
| Resource not found | `404 Not Found` | `ResourceNotFoundException` |
| Database integrity violation | `400 Bad Request` | `DatabaseException` |
| Validation failure | `422 Unprocessable Content` | `MethodArgumentNotValidException` |
 
Missing or invalid tokens return `401 Unauthorized`, and insufficient roles return `403 Forbidden`.
 
---
 
<div id='validationRules'/>
 
## Validation Rules
 
| DTO | Field | Rule |
|---|---|---|
| `CityDTO` | `name` | Required, must not be blank |
| `EventDTO` | `name` | Required, must not be blank |
| `EventDTO` | `date` | Must not be in the past |
| `EventDTO` | `cityId` | Required |
 
---
 
<div id='seedingData'/>
 
## Seeding Data
 
On startup, `import.sql` populates the H2 database with cities, events, roles and two users:
 
| Email | Password | Roles |
|---|---|---|
| `ana@gmail.com` | `123456` | `ROLE_CLIENT` |
| `bob@gmail.com` | `123456` | `ROLE_CLIENT`, `ROLE_ADMIN` |
 
These credentials are for local testing only.
 
---
 
<div id='runningLocally'/>
 
## Running Locally
 
```bash
./mvnw spring-boot:run
```
 
The API will be available at `http://localhost:8080`, and the H2 console at `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:testdb`, user `sa`).
 
Example token request, using the default development client:
 
```bash
curl -X POST http://localhost:8080/oauth2/token \
  -u myclientid:myclientsecret \
  -d grant_type=password \
  -d username=ana@gmail.com \
  -d password=123456
```
 
---
 
<div id='runningTests'/>
 
## Running Tests
 
The integration tests use the H2 database:
 
```bash
./mvnw test -Dtest='*IT'
```
 
<div align='right'>
 
  [Back to top of page ⬆️](#top)
 
</div>
 
