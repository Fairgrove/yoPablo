# Project Overview
This project is a learning platform only intended to be used by very few people. Currently only 2 people. However it should still be dynamically scalable, in the sense that it should be able to handle any amount of users in its design in terms of adding new users or adding new lessons to the system.

Each 
- A **Language** (e.g. Spanish) has multiple **Levels** (e.g. A1, A1.2), which is designed by the users.
- Each **Level** has a set of **Lessons** and **Practice sections**.
- Each **Lesson** has written content written in markdown and a list of vocabulary words that are important in that lesson
- Each **Practice sessions** (e.g. "At the grocery store") has a set of **Scenarios**
- Each **Scenario** has written content, written in markdown, and a list of vocabulary words that are important in that lesson
Once a lesson or practice session has been completed, the user can "mark" it for completion, and 
## FRONTEND: Overall structure of the platform
There will be 4 tabs always visible on the page and a dropdown menu to choose a User. There will be no need for login since this is a closed, trust based system where no user has any incentive to affect other users data. The elements at the top are as follows

**Left aligned**:
```
[Project Name]
```

**Center aligned**:
```
[Dashboard] [Languages] [Statistics]
```

**Right aligned**:
```
[SETTINGS_BUTTON] [USER_DROPDOWN]
```


Whatever user is selected will be reflected on the entire page. The page will never show data from an user that is not selected.
### Dashboard
Dashboard shows the languages the user is currently learning. 
each language is its own element, which contains the following information:
- Name
- level
- progress bar with percentage of completion and current lesson / total lessons
- Continue learning button, which takes the user to the newest lesson


## Data structure
A mermaid diagram of how the data must be structured.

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


## Home page


# notes

settings saved in person
This is my first project of this kind, make the README an comprehensive overview of how the project is put together, ideally with clarifying `mermaid` diagrams.
ideally an exe of some sort that starts the local webserver.  
lessons created in markdown and should be rendered in the lesson view
database - litestream with cloudflare R2 free plan -- include a tracker in local server to ensure 
free plan is not exceeded
db operations and storage trackers
settings screen
- darkmode switch
- language `{enlish, spanish}`
- db metrics - cloudflare REST API has this information
	- storage 
	- Class A operations
	- Class B operations
