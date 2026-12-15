# Running Training Dashboard — Database ERD

```mermaid
erDiagram
    auth_users ||--|| profiles : "has profile"
    profiles ||--o{ session_plans : plans
    profiles ||--o{ activities : completes
    profiles ||--o{ weekly_targets : sets
    profiles ||--o{ activity_imports : imports
    profiles o|--o{ exercises : creates

    session_plans ||--o{ activity_plans : contains
    session_plans o|--o| activities : "fulfilled by"
    session_plans ||--o{ exercise_plans : prescribes
    exercises ||--o{ exercise_plans : references

    activities ||--o{ activity_files : attaches
    activities ||--o{ activity_imports : imported_as
    activities ||--o| runs : details
    activities ||--o{ run_samples : records
    activities ||--o{ run_laps : splits
    activities ||--o{ strength_sets : contains
    activities ||--o{ plyometric_sets : contains

    exercises ||--o{ strength_sets : performed
    exercises ||--o{ plyometric_sets : performed
    exercises ||--o{ exercise_muscle_groups : targets
    muscle_groups ||--o{ exercise_muscle_groups : classifies

    auth_users {
        uuid id PK
    }
    profiles {
        uuid id PK, FK
        text display_name "NN"
        text timezone "D: UTC"
        text preferred_distance_unit "D: miles"
        text preferred_weight_unit "D: pounds"
        text preferred_swim_unit "D: yards"
    }
    session_plans {
        uuid id PK
        uuid profile_id FK
        text activity_type
        text title
        date scheduled_date
        timestamptz scheduled_start
        integer planned_duration_seconds
        numeric planned_distance_meters
        text target_intensity
        text status
    }
    activity_plans {
        uuid id PK
        uuid planned_activity_id FK
        integer sequence
        text step_type
        integer repeat_count
        integer target_duration_seconds
        numeric target_distance_meters
        numeric target_pace_min_per_km
        integer target_heart_rate_bpm
        text target_intensity
    }
    exercise_plans {
        uuid id PK
        uuid planned_activity_id FK
        uuid exercise_id FK
        integer sequence
        integer target_sets
        integer target_reps
        numeric target_load_kg
        integer target_duration_seconds
        integer target_ground_contacts
    }
    activities {
        uuid id PK
        uuid profile_id FK
        uuid planned_activity_id FK, UK
        text activity_type
        text source
        timestamptz started_at
        integer duration_seconds
        numeric distance_meters
        numeric elevation_gain_meters
    }
    activity_files {
        uuid id PK
        uuid activity_id FK
        text file_type
        text storage_provider
        text storage_path
        text external_reference
        text checksum_sha256
    }
    activity_imports {
        uuid id PK
        uuid profile_id FK
        uuid activity_id FK
        uuid activity_file_id FK
        text source
        text external_activity_id
        text import_status
    }
    runs {
        uuid activity_id PK, FK
        integer average_heart_rate_bpm
        integer max_heart_rate_bpm
        numeric average_cadence_spm
        numeric average_power_watts
        numeric calories_kcal
    }
    run_samples {
        bigint id PK
        uuid activity_id FK
        integer sample_index
        timestamptz recorded_at
        numeric distance_meters
        numeric speed_mps
        integer heart_rate_bpm
        numeric cadence_spm
        numeric power_watts
        jsonb raw_fields
    }
    run_laps {
        uuid id PK
        uuid activity_id FK
        integer lap_number
        integer duration_seconds
        numeric distance_meters
        numeric average_speed_mps
    }
    exercises {
        uuid id PK
        uuid profile_id FK
        text name
        text exercise_type
        text equipment
    }
    muscle_groups {
        bigint id PK
        text name
    }
    exercise_muscle_groups {
        uuid exercise_id PK, FK
        bigint muscle_group_id PK, FK
        text emphasis
    }
    strength_sets {
        uuid id PK
        uuid activity_id FK
        uuid exercise_id FK
        integer set_number
        integer reps
        numeric load_kg
    }
    plyometric_sets {
        uuid id PK
        uuid activity_id FK
        uuid exercise_id FK
        integer set_number
        integer ground_contacts
        text intensity_level
    }
    weekly_targets {
        uuid id PK
        uuid profile_id FK
        date week_start_date
        text activity_type
        integer target_sessions
        integer target_duration_seconds
        numeric target_distance_meters
        integer target_sets
        integer target_ground_contacts
    }
```

## Design notes

- `profiles.id` is the authenticated Supabase user ID (`auth.users.id`).
- All distances are stored in meters and loads in kilograms. The app converts to miles and pounds for display.
- `session_plans` and `activities` are separate. A completed activity can optionally reference the plan it fulfilled; the unique foreign key makes that relationship one-to-one.
- A plan's completion is inferred from the linked completed activity. Planned status values are `planned`, `skipped`, and `cancelled`.
- Running workout segments are stored in `activity_plans`; planned lifting and plyometric prescriptions are stored in `exercise_plans`.
- `run_samples.raw_fields` preserves additional FIT record fields that are not yet represented by typed columns.
- Original FIT files are not stored in Postgres. `activity_files` stores metadata and a storage path or external reference so originals can remain in local/server storage or COROS/Strava.
- Strength is stored per set. Plyometrics are stored per set with ground-contact counts.
- No RPE, RIR, rest-interval, or warm-up-set tracking fields are included.
- `weekly_targets` supports weekly goal tracking independently of the individual planned sessions.
- RLS policies scope user-owned records to `auth.uid()`. Shared catalog exercises have `profile_id IS NULL`.
