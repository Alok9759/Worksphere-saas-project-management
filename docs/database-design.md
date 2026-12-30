
# WorkSphere Database Design

## Main Tables

1. User
2. Organization
3. Membership
4. Project
5. ProjectMember
6. Task
7. Comment
8. Notification

## Relationships

- User to Membership: One-to-Many
- Organization to Membership: One-to-Many
- Organization to Project: One-to-Many
- Project to ProjectMember: One-to-Many
- User to ProjectMember: One-to-Many
- Project to Task: One-to-Many
- Task to Comment: One-to-Many
- User to Comment: One-to-Many
- User to Notification: One-to-Many

## Important Constraints

- A user cannot have duplicate membership in the same organization.
- A user cannot be added to the same project twice.
- Every project belongs to one organization.
- Every task belongs to one project.
- Users must have permission to access organization and project data.
