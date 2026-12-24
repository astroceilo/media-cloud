# System Architecture

## Baseline

Laravel 13 monolith; React + Inertia.js; Tailwind CSS + shadcn/ui; Vite;
MySQL; local hosting filesystem. Verify PHP/hosting compatibility before
creating the project.

## Logical flow

``` mermaid
flowchart TD
  B[React Browser UI] --> I[Inertia]
  I --> L[Laravel]
  L --> P[Authentication and Policies]
  L --> S[Actions and Services]
  S --> DB[(MySQL)]
  S --> FS[Hosting Filesystem]
  L --> A[Activity Logger]
  A --> DB
  B -->|Public HTTPS media URL| FS
```

## Access and data model decisions

Media delivery is public-by-URL in MVP: the browser or any external client can fetch a media file over HTTPS without a workspace session. Laravel authentication and Policies protect management operations, not public file retrieval. `is_protected` is a deletion safeguard, not a visibility setting.

Roles are stored in a `roles` table with `users.role_id`; seed `admin` and `media_user`. Usage classifications use a controlled `usage_types` table and the `media_asset_usage_type` many-to-many pivot, allowing multiple classifications per asset.

## Modules

Authentication/users; upload/storage; media library; metadata;
tags/collections; protection/authorization; Trash/recovery; activity
logs; settings.

## Backend boundaries

Controllers orchestrate HTTP only. Use Form Requests, Policies/Gates,
Eloquent, migrations, and focused Actions/Services for
upload/delete/restore/force-delete.

## Frontend boundaries

Inertia pages for navigation. Shared components for media cards, upload
queue, filters, dialogs, and status. Keep upload queue state independent
from library navigation.

## Storage

Store relative paths, not absolute server paths. Centralize public URL
generation in configuration/helper. "CDN URL" in MVP means a public
HTTPS media URL on the media subdomain, not necessarily an external CDN.

## Hosting observations to verify

Previously reported Hostinger plan characteristics: 20 GB disk, 2 GB RAM,
1 CPU core, and 400,000 inodes. Treat these as plan observations, not
application capacity guarantees. SSH has since been activated according
to the owner; verify an actual SSH connection. Production PHP web/CLI
versions, database server/version, upload limits, permissions, document
root, and process support still require verification.

## Deferred

No Redis, external object storage, transcoding, audio trim, public
registration, or WordPress API in MVP.
