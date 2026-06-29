# yoPablo
Learning platform :)

```mermaid
erDiagram
    LANGUAGE {
        string id PK
        string name
    }

    LEVEL {
        string id PK
        string language_id FK
        string name
        int order
    }

    LESSON {
        string id PK
        string level_id FK
        string title
        string content_markdown
        int order
    }

    PRACTICE {
        string id PK
        string level_id FK
        string name
        int order
    }

    SCENARIO {
        string id PK
        string practice_id FK
        string title
        string content_markdown
        int order
    }

    VOCABULARY {
        string id PK
        string language_id FK
        string word
    }

    LESSON_VOCABULARY {
        string id PK
        string lesson_id FK
        string vocabulary_id FK
    }

    SCENARIO_VOCABULARY {
        string id PK
        string scenario_id FK
        string vocabulary_id FK
    }

    PERSON {
        string id PK
        string name
    }

    PERSON_LANGUAGE {
        string id PK
        string person_id FK
        string language_id FK
    }

    COMPLETED_LESSON {
        string id PK
        string person_id FK
        string lesson_id FK
        timestamp completed_at
    }

    COMPLETED_SCENARIO {
        string id PK
        string person_id FK
        string scenario_id FK
        timestamp completed_at
    }

    LANGUAGE ||--o{ LEVEL : "has"
    LANGUAGE ||--o{ VOCABULARY : "has"
    LEVEL ||--o{ LESSON : "has"
    LEVEL ||--o{ PRACTICE : "has"
    PRACTICE ||--o{ SCENARIO : "has"
    LESSON ||--o{ LESSON_VOCABULARY : "has"
    SCENARIO ||--o{ SCENARIO_VOCABULARY : "has"
    VOCABULARY ||--o{ LESSON_VOCABULARY : "referenced in"
    VOCABULARY ||--o{ SCENARIO_VOCABULARY : "referenced in"
    PERSON ||--o{ PERSON_LANGUAGE : "studies"
    LANGUAGE ||--o{ PERSON_LANGUAGE : "studied by"
    PERSON ||--o{ COMPLETED_LESSON : "has completed"
    LESSON ||--o{ COMPLETED_LESSON : "completed by"
    PERSON ||--o{ COMPLETED_SCENARIO : "has completed"
    SCENARIO ||--o{ COMPLETED_SCENARIO : "completed by"

```
