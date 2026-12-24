# Product Requirements Document

## Overview

TemuHari Media is a private web application for managing reusable audio
and video files used in TemuHari digital wedding invitations, themes,
and client projects.

## Problem

WordPress media is suitable for images and ordinary uploads, but
reusable audio/video assets have different lifecycle and management
needs. The owner needs one shared library, reliable URLs, protection for
important theme assets, and traceable changes.

## Goals

-   Centralize audio and video.
-   Make upload, search, filter, preview, and URL copying
    straightforward.
-   Preserve original files and avoid unnecessary processing.
-   Protect important theme assets from deletion (protection does not make a public asset private).
-   Audit user actions.
-   Deploy to `media.temuhari.com` on the existing hosting, subject to
    verification.

## MVP non-goals

-   Image management; WordPress remains primary for images.
-   Public registration.
-   WordPress API/plugin integration.
-   Cloudflare R2 or other external object storage.
-   Video transcoding/adaptive streaming.
-   Audio trimming/editor.
-   Custom role builder or complex team hierarchy.

## Users

**Admin:** manages users, settings, protected assets, Trash, permanent
deletion, and all logs.

**Media User:** views all media, uploads, edits metadata, copies URLs,
manages shared collections, deletes any non-protected media, and sees
own logs.

## Main journeys

1.  Admin signs in and creates media-user accounts.
2.  User uploads one or multiple audio/video files.
3.  Server validates and stores original; database record is created;
    public URL is returned. MVP media delivery is public-by-URL: anyone who obtains the URL can access the file without signing in.
4.  User searches library and copies URL into WordPress.
5.  Admin marks theme assets as Protected to prevent deletion by Media Users; Protected does not restrict public URL access.
6.  User deletes a non-protected asset; it enters Trash.
7.  Admin restores or permanently deletes.
8.  Admin reviews all logs; user sees own logs.

## Product principles

Fast and simple; shared by default; explicit protection; optional
metadata; preserve originals; destructive actions auditable.

## Success criteria

Valid audio/video uploads produce working URLs; invalid/oversized
uploads are rejected; per-file progress is visible; protected deletion
is denied server-side; logs obey role scope; Trash restore and permanent
delete keep database/files consistent.
