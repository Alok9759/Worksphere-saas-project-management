# WorkSphere — Entity Relationship Diagram

This is the initial shared-database design for WorkSphere. It shows the eight core entities
and their relationships. `User` represents Django's configured user model.

```mermaid
erDiagram
    USER {
        int id PK
        string username
        string email
    }

    ORGANIZATION {
        int id PK
        string name
        datetime created_at
        int created_by FK
    }

    MEMBERSHIP {
        int id PK
        int user_id FK
        int organization_id FK
        string role
        datetime joined_at
    }

    PROJECT {
        int id PK
        int organization_id FK
        string name
        string description
        int created_by FK
        string status
        datetime created_at
    }

    PROJECT_MEMBER {
        int id PK
        int project_id FK
        int user_id FK
        datetime joined_at
    }

    TASK {
        int id PK
        int project_id FK
        string title
        string description
        string status
        string priority
        int assigned_to_id FK
        int created_by_id FK
        date due_date
        datetime created_at
        datetime updated_at
    }

    COMMENT {
        int id PK
        int task_id FK
        int user_id FK
        text body
        datetime created_at
    }

    NOTIFICATION {
        int id PK
        int user_id FK
        string message
        boolean is_read
        datetime created_at
    }

    USER ||--o{ MEMBERSHIP : has
    ORGANIZATION ||--o{ MEMBERSHIP : includes
    USER ||--o{ ORGANIZATION : creates
    ORGANIZATION ||--o{ PROJECT : owns
    USER ||--o{ PROJECT : creates
    PROJECT ||--o{ PROJECT_MEMBER : has
    USER ||--o{ PROJECT_MEMBER : joins
    PROJECT ||--o{ TASK : contains
    USER o|--o{ TASK : is_assigned
    USER ||--o{ TASK : creates
    TASK ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes
    USER ||--o{ NOTIFICATION : receives
```

## Relationship and constraint notes

- A user can belong to many organizations; an organization can have many users.
  `MEMBERSHIP` connects them and stores the user's organization-specific role.
- Add a unique constraint on `(user_id, organization_id)` in `MEMBERSHIP`.
- Each project belongs to exactly one organization.
- `PROJECT_MEMBER` controls access to individual projects. Add a unique constraint on
  `(project_id, user_id)`.
- Each task belongs to exactly one project. `assigned_to_id` is optional until a task is
  assigned; `created_by_id` identifies who created it.
- Each comment belongs to one task and has one author.
- Each notification belongs to the user who receives it.
- The diagram shows relationships, not the complete authorization rules. The backend must
  verify organization membership and project access on every protected request.
- `USER` is Django's configured user model; do not create a second user table if using
  Django authentication.

## Scope

This is the first-pass diagram for the eight core tables. Invitation and ActivityLog can be
added in a later iteration. The diagram intentionally does not include every optional field.
