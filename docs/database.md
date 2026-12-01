# Adatbázis-terv

```mermaid
erDiagram
    users ||--o{ team_members : "tagja"
    teams ||--o{ team_members : "tagjai"
    teams ||--o{ projects : "tartalmaz"
    projects ||--o{ tasks : "tartalmaz"
    users ||--o{ tasks : "létrehozza (creator_id)"
    users |o--o{ tasks : "felelős (assignee_id)"
    tasks ||--o{ comments : "tartalmaz"
    users ||--o{ comments : "írja"
    projects ||--o{ activity_logs : "naplózza"
    users ||--o{ activity_logs : "végrehajtja"

    users {
        bigint id PK
        string name
        string email UK
        string password
        timestamps created_updated
    }
    teams {
        bigint id PK
        string name
        bigint owner_id FK
        timestamps created_updated
    }
    team_members {
        bigint id PK
        bigint team_id FK
        bigint user_id FK
        string role "owner, admin, member"
    }
    projects {
        bigint id PK
        bigint team_id FK
        string name
        text description
        timestamp archived_at "nullable"
        timestamp deleted_at "nullable"
        timestamps created_updated
    }
    tasks {
        bigint id PK
        bigint project_id FK
        string title
        text description "nullable"
        string status "TODO, IN_PROGRESS, REVIEW, DONE"
        string priority "LOW, MEDIUM, HIGH, URGENT"
        date due_date "nullable"
        int position
        bigint creator_id FK
        bigint assignee_id FK "nullable"
        timestamp deleted_at "nullable"
        timestamps created_updated
    }
    comments {
        bigint id PK
        bigint task_id FK
        bigint user_id FK
        text body
        timestamps created_updated
    }
    activity_logs {
        bigint id PK
        bigint project_id FK
        bigint task_id "nullable"
        bigint user_id FK
        string action
        json metadata "nullable"
        timestamp created_at
    }
```

## Megjegyzések

- `team_members`: unique constraint a `(team_id, user_id)` párosra.
- `tasks`: index a `(project_id, status, position)` mezőkön a Kanban miatt.
- `position` az oszlopon belüli sorrendet tárolja.