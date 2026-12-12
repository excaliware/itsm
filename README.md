# ITSM — Internal Service Management System

**Requirements specification — Version 0.1**

## 1. Business overview

Acme Corporation is a medium-sized enterprise with several departments and an internal IT department.

Employees use the ITSM system to report technical problems and request IT services. IT support agents manage these requests, investigate problems, communicate with employees and resolve tickets.

The system must provide traceability of ticket changes, controlled access to information and configurable business workflows.

### 1.1 Main business processes

1. An employee creates a ticket.
2. The ticket is assigned to an IT support team.
3. A team lead assigns it to an agent.
4. The agent investigates the problem.
5. The agent communicates with the employee when additional information is needed.
6. The agent resolves the ticket.
7. The employee or agent closes the ticket.

## 2. User roles

The application initially supports four roles.

| Role | Description |
|---|---|
| EMPLOYEE | An employee who reports issues and requests services. |
| AGENT | An IT support specialist who handles tickets. |
| TEAM_LEAD | A manager responsible for an IT support team. |
| ADMIN | A system administrator with access to all application functionality. |

A user belongs to at most one team. Employees do not need to belong to an IT team.

## 3. Functional requirements

### 3.1 Ticket management

**FR-001:** An employee must be able to create a ticket.

**FR-002:** A ticket must have a title, description, type and priority.

**FR-003:** Each ticket must have a unique identifier.

**FR-004:** Users must be able to retrieve tickets they are authorized to access.

**FR-005:** Users must be able to list and search tickets.

**FR-006:** The system must support two ticket types:
- INCIDENT — Something is broken or not working as expected.
- SERVICE_REQUEST — An employee needs a service, access or equipment.

**FR-007:** The system must support four priority levels:
- LOW
- MEDIUM
- HIGH
- CRITICAL

### 3.2 Assignment

**FR-008:** A ticket can be assigned to an IT support team.

**FR-009:** A ticket can be assigned to an individual agent.

**FR-010:** A team lead can assign tickets to members of their own team.

**FR-011:** An administrator can assign tickets to any team or agent.

**FR-012:** An assigned agent must belong to the ticket's assigned team.

### 3.3 Workflow management

**FR-013:** Every ticket must have a status.

**FR-014:** Users must only be able to perform permitted status transitions.

**FR-015:** Agents must be able to resolve tickets they are authorized to handle.

**FR-016:** Employees must be able to reopen their own resolved tickets.

**FR-017:** Closed tickets cannot be modified through the normal workflow.

### 3.4 Comments

**FR-018:** Authorized users must be able to add comments to tickets.

**FR-019:** Comments must have two visibility levels:
- PUBLIC — Visible to the ticket requester and authorized IT personnel.
- INTERNAL — Visible only to authorized IT personnel.

**FR-020:** Existing comments cannot be modified or deleted through the API.

### 3.5 Audit history

**FR-021:** The system must record important ticket changes.

**FR-022:** Each history record must contain:
- The user who performed the action.
- The date and time.
- The field that changed.
- The previous value.
- The new value.

**FR-023:** Audit records cannot be modified or deleted through the API.

### 3.6 Administration

**FR-024:** Administrators must be able to manage users.

**FR-025:** Administrators must be able to manage teams.

**FR-026:** Administrators must be able to deactivate users without deleting their historical records.

## 4. Ticket lifecycle

The following transitions are permitted:

| Current status | Next status | Who can perform it |
|---|---|---|
| OPEN | IN_PROGRESS | Agent, Team Lead, Admin |
| IN_PROGRESS | WAITING_FOR_REQUESTER | Agent, Team Lead, Admin |
| IN_PROGRESS | RESOLVED | Agent, Team Lead, Admin |
| WAITING_FOR_REQUESTER | IN_PROGRESS | Requester, Agent, Team Lead, Admin |
| WAITING_FOR_REQUESTER | RESOLVED | Agent, Team Lead, Admin |
| RESOLVED | CLOSED | Requester, Agent, Team Lead, Admin |
| RESOLVED | IN_PROGRESS | Requester, Agent, Team Lead, Admin |

A CLOSED ticket is terminal in the initial version.

Additional rules:

- A new ticket always starts with OPEN status.
- A ticket cannot be resolved without an assignee.
- A ticket cannot be assigned to an inactive agent.
- A ticket cannot be closed before it has been resolved.
- Reopening a resolved ticket clears its resolution timestamp.

## 5. Data model

### 5.1 User

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| email | VARCHAR(255) | Unique email |
| full_name | VARCHAR(150) | Employee name |
| password_hash | VARCHAR(255) | Password hash |
| role | VARCHAR(30) | User role |
| active | BOOLEAN | Account status |
| team_id | BIGINT | Optional team reference |
| created_at | TIMESTAMP | Creation date |

### 5.2 Team

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| name | VARCHAR(100) | Unique team name |
| description | VARCHAR(500) | Team description |
| active | BOOLEAN | Team status |
| created_at | TIMESTAMP | Creation date |

### 5.3 Ticket

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| title | VARCHAR(120) | Ticket title |
| description | TEXT | Detailed description |
| type | VARCHAR(30) | INCIDENT or SERVICE_REQUEST |
| priority | VARCHAR(20) | LOW, MEDIUM, HIGH, CRITICAL |
| status | VARCHAR(30) | Current status |
| requester_id | BIGINT | User who created the ticket |
| team_id | BIGINT | Assigned team, nullable |
| assignee_id | BIGINT | Assigned agent, nullable |
| created_at | TIMESTAMP | Creation date |
| updated_at | TIMESTAMP | Last modification |
| resolved_at | TIMESTAMP | Resolution date, nullable |
| closed_at | TIMESTAMP | Closure date, nullable |

### 5.4 TicketComment

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| ticket_id | BIGINT | Related ticket |
| author_id | BIGINT | Comment author |
| content | TEXT | Comment content |
| visibility | VARCHAR(20) | PUBLIC or INTERNAL |
| created_at | TIMESTAMP | Creation date |

### 5.5 TicketHistory

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| ticket_id | BIGINT | Related ticket |
| changed_by_id | BIGINT | User who made the change |
| field_name | VARCHAR(50) | Changed field |
| old_value | VARCHAR(255) | Previous value |
| new_value | VARCHAR(255) | New value |
| created_at | TIMESTAMP | Change date |

### 5.6 Entity relationships

- One Team has many Users.
- One User can belong to one Team.
- One User can create many Tickets.
- One Team can be assigned many Tickets.
- One User can be assigned many Tickets.
- One Ticket has many Comments.
- One User can write many Comments.
- One Ticket has many History records.

All relationships must use appropriate foreign keys.

## 6. Authorization rules

The initial authorization model is:

| Operation | Employee | Agent | Team Lead | Admin |
|---|---|---|---|---|
| Create ticket | Yes | Yes | Yes | Yes |
| View own tickets | Yes | Yes | Yes | Yes |
| View team tickets | No | Yes | Yes | Yes |
| View all tickets | No | No | No | Yes |
| Add public comment | Yes | Yes | Yes | Yes |
| Add internal note | No | Yes | Yes | Yes |
| Assign ticket | No | No | Own team | Any |
| Resolve ticket | No | Yes* | Yes* | Yes |
| Manage users | No | No | No | Yes |
| Manage teams | No | No | No | Yes |

*Agents and team leads may only resolve tickets within their authorization scope.

Additional authorization checks must be implemented at the service layer, not just at the controller level.

## 7. REST API conventions

The API base path is `/api`.

Initial endpoint design:

### Tickets

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /tickets | Create ticket |
| GET | /tickets | Search/list tickets |
| GET | /tickets/{id} | Retrieve ticket |
| PATCH | /tickets/{id} | Update permitted ticket fields |
| POST | /tickets/{id}/transitions | Change status |
| PUT | /tickets/{id}/assignment | Assign team/agent |

### Comments

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /tickets/{id}/comments | Add comment |
| GET | /tickets/{id}/comments | List comments |

### History

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /tickets/{id}/history | Retrieve ticket history |

### Users and teams

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /users | List users |
| POST | /users | Create user |
| GET | /teams | List teams |
| POST | /teams | Create team |

### HTTP conventions

- HTTP 200 — Successful retrieval or update.
- HTTP 201 — Successful resource creation.
- HTTP 204 — Successful operation without response body.
- HTTP 400 — Invalid request.
- HTTP 401 — Authentication required.
- HTTP 403 — Insufficient permissions.
- HTTP 404 — Resource not found.
- HTTP 409 — Business conflict.

Use DTOs for API requests and responses. Do not expose JPA entities directly.

Use a consistent error response format, preferably Spring's ProblemDetail support.

## 8. Technical requirements

- Java 21.
- Spring Boot.
- Spring Web.
- Spring Data JPA.
- Hibernate.
- PostgreSQL.
- Flyway.
- Spring Security.
- Jakarta Bean Validation.
- JUnit 5.
- Mockito.
- Testcontainers.
- Maven.
- Docker Compose.
- OpenAPI/Swagger.

Additional conventions:

1. Use `Instant` for timestamps and store timestamps consistently in UTC.
2. Use database migrations for all schema changes.
3. Store enums as strings rather than ordinal numbers.
4. Use appropriate database indexes and foreign key constraints.
5. Apply transaction boundaries in service-layer operations.
6. Use structured logging.
7. Never store plain-text passwords.
8. Write automated tests for business rules.

## 9. Out of scope for the initial version

The following features are intentionally excluded from the initial implementation:

- Frontend application.
- Mobile application.
- Email notifications.
- File attachments.
- Payment functionality.
- Microservices.
- Kafka and message brokers.
- Kubernetes.
- External customer access.
- Multi-tenant support.

These features can be considered later if there is a good reason to introduce them.

## 10. Definition of done

A feature is considered complete when:

- Its requirements have been implemented.
- Input validation is implemented.
- Relevant business rules are enforced.
- Appropriate automated tests pass.
- API documentation is updated.
- No known critical defects remain.
- The code has been reviewed.


