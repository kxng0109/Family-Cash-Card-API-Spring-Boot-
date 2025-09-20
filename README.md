# Family Cash Card API (Spring Boot)

**A simple RESTful API for managing virtual "cash cards", built while following the *Building a REST API with Spring Boot* course on Spring Academy.**

> **Course credit:** This project was implemented while following the *Building a REST API with Spring Boot* course on **Spring Academy** (part of the Spring Certified Professional learning path). I built and configured everything locally using **IntelliJ IDEA** and the Gradle wrapper; all course tests passed locally (20/20).

---

## Table of contents

* [About](#about)
* [Quick status](#quick-status)
* [API summary](#api-summary)
* [Domain model (JSON)](#domain-model-json)
* [Authentication & authorization](#authentication--authorization)
* [Running the app locally](#running-the-app-locally)
* [Running tests](#running-tests)
* [Examples (curl)](#examples-curl)
* [Project layout (important files)](#project-layout-important-files)
* [Acknowledgements](#acknowledgements)

---

## About

This repository contains a minimal, well-layered Spring Boot REST API that models a small family "cash card" system, an allowance-style digital card for children. The main purpose is educational: to demonstrate building a REST API using Spring Boot, Spring Web, Spring Data (JPA), and Spring Security while using a test-first approach.

## Quick status

* Implementation language: Java + Spring Boot
* Build: Gradle (Gradle wrapper included)
* Tests: **All course tests pass locally (20/20)**

## API summary

Base path: `/cashcards`

Paths implemented in `CashCardController`:

```
GET    /cashcards              -> list cash cards owned by the authenticated user
GET    /cashcards/{id}         -> fetch a single cash card (only if owned by the authenticated user)
POST   /cashcards              -> create a new cash card (owner set to authenticated user)
PUT    /cashcards/{id}         -> replace an existing cash card (owned by the authenticated user)
DELETE /cashcards/{id}         -> delete an existing cash card (owned by the authenticated user)
```

The controller enforces owner-based access (on top of role-based access control): users can only see and mutate their own cards. Pagination, sorting and default sort behavior are supported when listing cash cards.

### Pagination & sorting

The `GET /cashcards` endpoint accepts standard Spring pageable parameters:

* `page` — page index (0-based)
* `size` — page size
* `sort` — e.g. `sort=amount,desc` or `sort=amount,asc`

If no `sort` is specified, the controller will fall back to sorting by `amount` ascending.

## Domain model (JSON)

The `CashCard` record serializes/deserializes to JSON with three fields:

```json
{
  "id": 99,
  "amount": 123.45,
  "owner": "sarah1"
}
```

* `id` (Long) — database id
* `amount` (Double) — monetary amount on the card
* `owner` (String) — username who owns the card (set server-side on create)

## Authentication & authorization

* Authentication: HTTP Basic (configured via Spring Security)
* Authorization: requests to `/cashcards/**` require role `CARD-OWNER` (see `SecurityConfig`)
* Owner enforcement: controller and repository use `owner` to ensure users can only access their own records

The project includes an **in-memory** test user store (for demo/tests) with these users (defined in `SecurityConfig#testOnlyUsers`):

* `sarah1` / `abc123`  — role: `CARD-OWNER` (owns sample cards used in tests)
* `hank-owns-no-cards` / `qrs456` — role: `NON-OWNER` (useful to assert RBAC behavior)
* `kumar2` / `xyz789`  — role: `CARD-OWNER` (owns another sample card used in tests)

> These credentials exist only for the demo/test environment. Do **not** use these credentials in production.

## Running the app locally

1. Ensure you have a JDK (17+ recommended) installed.
2. Use the included Gradle wrapper to build and run.

Build:

```bash
./gradlew clean build
```

Run:

```bash
./gradlew bootRun
```

The app starts on the default Spring Boot port (configured in `application.properties`) unless you override it. But for real though, why are you running the app? Just run the tests.

## Running tests

To run the test suite:

```bash
./gradlew test
```

The test suite included with the course contains both integration tests (using `TestRestTemplate`) and JSON serialization tests (`@JsonTest`). Locally, all tests pass (20/20).

## Examples (curl)

List cash cards (page, size, sort supported):

```bash
curl -u sarah1:abc123 "http://localhost:8080/cashcards?page=0&size=10&sort=amount,desc"
```

Get a cash card by id:

```bash
curl -u sarah1:abc123 http://localhost:8080/cashcards/99
```

Create a cash card (owner is set to the authenticated user):

```bash
curl -u sarah1:abc123 -X POST http://localhost:8080/cashcards \
  -H "Content-Type: application/json" \
  -d '{"amount":250.00}' -v
```

Update a card (PUT — full replace):

```bash
curl -u sarah1:abc123 -X PUT http://localhost:8080/cashcards/99 \
  -H "Content-Type: application/json" \
  -d '{"amount":19.99}' -v
```

Delete a card:

```bash
curl -u sarah1:abc123 -X DELETE http://localhost:8080/cashcards/99 -v
```

> Note: JSON bodies don't need to include `owner` when creating, the server sets the owner to the authenticated username.

## Project layout (important files)

* `src/main/java/example/cashcard/CashCard.java` — record representing the entity
* `src/main/java/example/cashcard/CashCardController.java` — REST controller (endpoints described above)
* `src/main/java/example/cashcard/CashCardRepository.java` — Spring Data repository (owner-aware queries)
* `src/main/java/example/cashcard/SecurityConfig.java` — Security: in-memory users, role rules, basic auth
* `src/main/resources/schema.sql` — DB schema used for initialization
* `src/test/resources/*` — JSON fixtures and `data.sql` used by tests

## Acknowledgements

This project is an educational implementation of the Family Cash Card application built while following the Spring Academy course *Building a REST API with Spring Boot* in the Spring Professional Learning Path. Credit to Spring Academy for the course material and labs.

---
