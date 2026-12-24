# ADR-002: Shared Workspace and Roles

Status: Accepted.

Decision: Two roles only (`admin`, `media_user`) in MVP. Roles are represented by a dedicated `roles` table; `users.role_id` is a foreign key. Seed the two supported roles. No custom role editor is included in MVP. All authenticated users share media, tags, and collections.

Consequences: Uploader identity is audit attribution, not ownership isolation. Media Users may delete any non-protected asset. Admin controls protection, users, configuration, restore, and permanent deletion. Policies/Gates enforce permissions server-side.
