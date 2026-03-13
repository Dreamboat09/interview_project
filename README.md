# Go HTTP API

A simple REST API built with Go's standard `net/http` package.

## Requirements

- Go 1.22+

## Project Structure

```
go-api/
├── main.go       # Server setup, data models, entry point
├── handlers.go   # HTTP handler functions
├── go.mod        # Module definition
└── README.md
```

## Run

```bash
go run .
```

Server starts on `http://localhost:8080`

## Endpoints

### GET /
Returns a plain text greeting.

```bash
curl http://localhost:8080/
# Hello, World
```

---

### GET /users
Returns all users as a JSON array.

```bash
curl http://localhost:8080/users
# [{"id":1,"name":"John"},{"id":2,"name":"Sarah"}]
```

---

### GET /users?id={id}
Returns a single user by ID. Returns `404` if not found.

```bash
curl http://localhost:8080/users?id=1
# {"id":1,"name":"John"}

curl http://localhost:8080/users?id=99
# {"error":"user not found"}  →  404 Not Found
```

## HTTP Status Codes

| Scenario             | Status Code       |
|----------------------|-------------------|
| Success              | `200 OK`          |
| Invalid ID format    | `400 Bad Request` |
| User not found       | `404 Not Found`   |
