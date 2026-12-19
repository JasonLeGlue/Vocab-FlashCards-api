```mermaid
erDiagram

    FLASHCARD {
        int id PK
        string word
        string translation
        string gender
        string partOfSpeech
        int dialect_Id FK
        bool isDefault
    }

    DECK {
        int id PK
        int user_Id FK
        string name
        string description
        bool includesDefault
        bool isPublic
    }

    DECKCARD {
        int id PK
        int card_Id FK
        int deck_Id FK
    }

    DIALECT {
        int id PK
        string name
        string article_HTML
        string map_Url
    }

    COMPLETIONS {
        int id PK
        int user_Id FK
        int deck_Card_Id FK
        dateTime completion_Time
        bool is_Correct
    }

    USER {
        int id PK
        string username
        string description
        string imageUrl
        bool isAdmin
    }

    FLASHCARD }o--|| DIALECT : "is of"
    DECK }o--|| USER : "created by"
    DECKCARD ||--|| FLASHCARD : "contains"
    DECKCARD ||--|| DECK : "is of"
    USER ||--o{ COMPLETIONS : "has"
    DECKCARD ||--o{ COMPLETIONS : "has"




```
