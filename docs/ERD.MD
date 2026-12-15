```mermaid

erDiagram
    PROFILES ||--o{ ACTIVITIES : owns
    PROFILES ||--o{ SLEEP_RECORDS : owns
    ACTIVITIES ||--o{ ACTIVITY_FILES : has
    ACTIVITIES ||--o| RUNS : has
    RUNS ||--o{ RUN_SAMPLES : contains
    RUNS ||--o{ RUN_LAPS : contains
    ACTIVITIES ||--o{ STRENGTH_SETS : contains
    ACTIVITIES ||--o{ PLYOMETRIC_SETS : contains
    EXERCISES ||--o{ STRENGTH_SETS : performed_as
    EXERCISES ||--o{ PLYOMETRIC_SETS : performed_as
    EXERCISES ||--o{ EXERCISE_MUSCLE_GROUPS : targets

    PROFILES {
        uuid id PK
        text display_name
    }

    ACTIVITIES {
        uuid id PK
        uuid user_id FK
        text activity_type
        text source
        timestamptz start_time
        integer duration_seconds
    }

    ACTIVITY_FILES {
        uuid id PK
        uuid activity_id FK
        text storage_key
        text file_hash
    }

    RUNS {
        uuid activity_id PK,FK
        numeric distance_meters
        numeric avg_heart_rate
        numeric avg_speed_mps
    }

    RUN_SAMPLES {
        bigint id PK
        uuid activity_id FK
        numeric elapsed_seconds
        numeric distance_meters
        numeric heart_rate
        numeric speed_mps
        numeric latitude
        numeric longitude
    }

    RUN_LAPS {
        uuid id PK
        uuid activity_id FK
        integer lap_number
        numeric distance_meters
        numeric duration_seconds
    }

    EXERCISES {
        uuid id PK
        uuid user_id
        text name
        text category
    }

    EXERCISE_MUSCLE_GROUPS {
        uuid exercise_id PK,FK
        text muscle_group PK
    }

    STRENGTH_SETS {
        uuid id PK
        uuid activity_id FK
        uuid exercise_id FK
        numeric weight_kg
        integer repetitions
    }

    PLYOMETRIC_SETS {
        uuid id PK
        uuid activity_id FK
        uuid exercise_id FK
        integer ground_contacts
    }

    SLEEP_RECORDS {
        uuid id PK
        uuid user_id FK
        timestamptz start_time
        timestamptz end_time
        integer duration_seconds
    }
```