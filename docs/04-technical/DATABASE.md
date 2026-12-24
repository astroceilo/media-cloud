# Database Design — Initial ERD

Status: Logical baseline for MVP, to be translated into Laravel migrations and reviewed before implementation.

## Entity relationship model

```mermaid
erDiagram
  ROLES ||--o{ USERS : assigned
  USERS ||--o{ MEDIA_ASSETS : uploads
  USERS ||--o{ MEDIA_COLLECTIONS : creates
  USERS ||--o{ MEDIA_TAGS : creates
  USERS ||--o{ ACTIVITY_LOGS : performs
  MEDIA_ASSETS }o--o{ MEDIA_COLLECTIONS : grouped_in
  MEDIA_ASSETS }o--o{ MEDIA_TAGS : labeled_with
  MEDIA_ASSETS }o--o{ USAGE_TYPES : classified_as

  ROLES { bigint id PK
    string name UK }
  USERS { bigint id PK
    bigint role_id FK
    string name
    string email UK
    string password
    boolean is_active }
  MEDIA_ASSETS { bigint id PK
    bigint user_id FK
    string original_name
    string stored_name
    string media_type
    string mime_type
    string extension
    bigint size_bytes
    string disk
    string storage_path
    json metadata
    boolean is_protected
    timestamp deleted_at }
  MEDIA_COLLECTIONS { bigint id PK
    bigint created_by FK
    string name
    text description }
  MEDIA_TAGS { bigint id PK
    bigint created_by FK
    string name }
  USAGE_TYPES { bigint id PK
    string name UK
    string slug UK }
  ACTIVITY_LOGS { bigint id PK
    bigint user_id FK
    string action
    string subject_type
    bigint subject_id
    text description
    json properties
    string ip_address }
```

## Required pivot tables

- `media_collection_items`: unique `(media_asset_id, media_collection_id)`.
- `media_asset_tag`: unique `(media_asset_id, media_tag_id)`.
- `media_asset_usage_type`: unique `(media_asset_id, usage_type_id)`.

These are many-to-many relationships. A media asset may have zero or more collections, tags, and usage classifications. Usage classifications are controlled shared values, not free text.

## Responsibilities and rules

- `roles`: seeded with exactly `admin` and `media_user` for MVP. `users.role_id` references this table. No custom role editor in MVP.
- `users`: private accounts; no public registration.
- `media_assets`: one row per file; uploader is attribution, not ownership isolation. `metadata` holds optional extracted technical/audio fields. `is_protected` prevents Media Users from deleting the asset; it does not make the file private. `deleted_at` supports Trash.
- `media_collections`: shared collections; creator is attribution, not ownership isolation.
- `media_tags`: shared tags. Tag normalization/case-insensitive uniqueness remains an open decision.
- `usage_types`: controlled vocabulary for themes or usage contexts; seed initial values only after product owner confirms the vocabulary.
- `activity_logs`: append-oriented audit history. Media User queries are scoped to the authenticated user. Subject references must remain useful after permanent deletion; do not cascade-delete logs.

## Public file delivery

MVP media files are public-by-URL. The application returns a stable HTTPS URL for successfully uploaded media. Authentication is required for workspace operations (upload, metadata editing, deletion, collections, user administration), but not for fetching a public file. Treat the URL as shareable, not as an authorization secret. Do not expose private application files, `.env`, or source code through the web root.

Protected status is a deletion safeguard only. It does not revoke or restrict an already-public URL. If private/signed delivery is needed later, it requires a separate design and migration.

## Indexes and implementation notes

Consider indexes on `(media_type, created_at)`, `(user_id, created_at)`, `(is_protected, deleted_at)`, `deleted_at`, and `(activity_logs.user_id, created_at)`. Add unique constraints to pivot pairs and role/usage slugs. Store relative paths, never absolute server paths. Do not store file binaries in MySQL. A future `parent_asset_id` can link trimmed audio to its source in V2; do not add it until needed.
