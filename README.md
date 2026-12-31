# Helpdesk & Ticket Management System

A full-stack Helpdesk & Ticket Management System built with **React, Spring Boot, and PostgreSQL**. The application provides a workflow for managing users, support teams, ticket categories, support tickets, assignments, and ticket comments.

This repository is the **main project landing page**. The frontend and backend source code are maintained separately.

## Repositories

| Component | Technology | Repository |
|---|---|---|
| Frontend | React 19, Vite 6, Axios, React Router DOM, CSS3 | [Helperdesk_Frontend](https://github.com/mayanksoni1101/Helperdesk_Frontend) |
| Backend | Java 25, Spring Boot 4.x, Spring Data JPA, Hibernate | [HelperdeskAndTicketManagementSystem](https://github.com/mayanksoni1101/HelperdeskAndTicketManagementSystem) |
| Database | PostgreSQL | Configured by the backend application |

## Project Overview

The system brings together a React user interface and a Spring Boot REST API. Users can create and manage support tickets, categorize requests, assign tickets to support agents, update ticket status and priority, and collaborate through comments. Administrative screens provide CRUD operations for users, teams, and categories.

## Application Screenshots

The following screenshots show the current frontend implementation.

<table>
  <tr>
    <td width="50%">
      <strong>Tickets Dashboard</strong><br/>
      <img src="screenshots/dashboard.webp" alt="Tickets dashboard showing ticket metrics, filters, ticket list, and pagination" width="100%"/>
    </td>
    <td width="50%">
      <strong>Create New Ticket</strong><br/>
      <img src="screenshots/create-ticket.webp" alt="Create new ticket form" width="100%"/>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Ticket Details and Comments</strong><br/>
      <img src="screenshots/ticket-details.webp" alt="Ticket details page with status, agent assignment, and comments" width="100%"/>
    </td>
    <td width="50%">
      <strong>Admin Panel</strong><br/>
      <img src="screenshots/admin-panel.webp" alt="Admin panel for user, team, and category management" width="100%"/>
    </td>
  </tr>
</table>

## Key Features

### Ticket Dashboard
- Dashboard KPI cards for ticket counts and statuses.
- Server-side filtering by ticket status and priority.
- Pagination and ticket deletion.

### Ticket Management
- Create tickets using categories and users loaded from the backend.
- View ticket details.
- Update ticket status and priority.
- Assign tickets to support agents.
- Add, view, and delete ticket comments.

### Administration
- Create, view, update, and delete users.
- Manage support teams.
- Manage ticket categories.
- Display API errors and confirmation prompts in the interface.

### Backend Capabilities
- REST API organized into controller, service, and repository layers.
- Spring Data JPA and Hibernate persistence with PostgreSQL.
- Request validation using Jakarta Validation.
- Centralized exception handling with `@RestControllerAdvice`.
- Paginated data retrieval.
- API documentation through Springdoc OpenAPI, when enabled.

## Technology Stack

**Frontend**
- React 19
- Vite 6
- JavaScript
- Axios
- React Router DOM
- CSS3

**Backend**
- Java 25
- Spring Boot 4.x
- Spring Web MVC
- Spring Data JPA
- Hibernate
- Jakarta Validation
- Maven
- Springdoc OpenAPI

**Database and API testing**
- PostgreSQL
- Bruno

## Architecture

```text
             User
              |
              v
      React 19 + Vite UI
              |
            Axios
              |
              v
       Spring Boot REST API
              |
       Controller Layer
              |
         Service Layer
              |
       Repository Layer
              |
              v
         PostgreSQL
```

The frontend and backend are maintained in separate repositories so each application can be developed and configured independently.

## Run the Project Locally

You need:
- JDK 25
- Maven
- Node.js and npm
- PostgreSQL

### 1. Start the backend

Clone the [backend repository](https://github.com/mayanksoni1101/HelperdeskAndTicketManagementSystem), create the PostgreSQL database, and configure the database connection using the backend README instructions.

Example database creation:

```sql
CREATE DATABASE helperdesk_db;
```

Configure the backend environment variables `DB_USERNAME` and `DB_PASSWORD` as described in its README, then start the application:

```bash
mvn spring-boot:run
```

The backend is expected to run at `http://localhost:8080` with the current local frontend configuration.

### 2. Start the frontend

Clone the [frontend repository](https://github.com/mayanksoni1101/Helperdesk_Frontend):

```bash
git clone https://github.com/mayanksoni1101/Helperdesk_Frontend.git
cd Helperdesk_Frontend
npm install
```

Create a `.env` file in the frontend project root:

```env
VITE_API_BASE_URL=http://localhost:8080/api
```

Start the Vite development server:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser. Ensure the backend CORS configuration permits the frontend origin.

For the exact API routes, database configuration, Bruno collection, and troubleshooting details, refer to the individual repository READMEs.

## API Testing and Documentation

The backend repository includes a Bruno collection with requests for the Users, Teams, Categories, Tickets, and Comments modules.

When the backend is running and Springdoc OpenAPI is enabled, the Swagger UI is available at:

`http://localhost:8080/swagger-ui/index.html`

## Future Enhancements

Potential next improvements include:
- Authentication and authorization with Spring Security.
- JWT-based authentication and role-based access control.
- Dedicated login and registration experience.
- Automated unit and integration tests.
- Docker-based local setup.
- Cloud deployment.

These are planned enhancements and should not be considered implemented features yet.

## Project Links

- **Main project:** [Helpdesk-Ticket-Management-System](https://github.com/mayanksoni1101/Helpdesk-Ticket-Management-System)
- **Frontend:** [Helperdesk_Frontend](https://github.com/mayanksoni1101/Helperdesk_Frontend)
- **Backend:** [HelperdeskAndTicketManagementSystem](https://github.com/mayanksoni1101/HelperdeskAndTicketManagementSystem)

## Author

**Mayank Soni**

[GitHub Profile](https://github.com/mayanksoni1101)

---

If you explore this project, feedback and suggestions are welcome.
