# Messenger REST API

A RESTful messenger backend built with **JAX-RS (Jersey 3)**. It exposes resources for messages, comments and user profiles, and shows core REST practices: proper status codes, HATEOAS links, filtering and pagination, and centralised exception handling.

## ✨ Features

- **Messages:** full CRUD on `/messages`, returning `201 Created` with a `Location` header on create
- **Comments:** nested sub-resource at `/messages/{messageId}/comments`
- **Profiles:** full CRUD on `/profiles/{profileName}`
- **HATEOAS:** each message includes `self`, `profile` and `comments` links
- **Filtering and pagination:** `?year=`, `?start=` and `?size=` query params through a `@BeanParam` filter bean
- **Exception mapping:** `DataNotFoundException` and a generic mapper return clean JSON error responses
- **Content negotiation:** JSON and XML responses

## 🛠️ Tech Stack

Java · JAX-RS (Jersey 3.1) · JSON-B · JAXB · Maven · Servlet container (Tomcat)

## 📡 Endpoints

Base URL: `/webapi`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/messages` | List messages (supports `year`, `start`, `size`) |
| POST | `/messages` | Create a message |
| GET | `/messages/{id}` | Get a message with HATEOAS links |
| PUT | `/messages/{id}` | Update a message |
| DELETE | `/messages/{id}` | Delete a message |
| GET / POST | `/messages/{id}/comments` | List or add comments |
| GET / PUT / DELETE | `/messages/{id}/comments/{commentId}` | Manage a single comment |
| GET / POST | `/profiles` | List or create profiles |
| GET / PUT / DELETE | `/profiles/{profileName}` | Manage a single profile |

## 🚀 Running Locally

1. Clone the repo and import it into Eclipse (or any IDE) as a Maven project.
2. Build with `mvn clean package`.
3. Deploy the WAR to Apache Tomcat 10+ and open `http://localhost:8080/MessengerRestAPI/webapi/messages`.

> Data is stored in memory, so it resets on restart. This project was built for learning REST API design.
