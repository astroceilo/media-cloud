# ADR-004: Upload Queue and Optional Metadata

Status: Accepted for MVP.

Decision: Single and multiple upload with per-file progress/status. Metadata extraction is best-effort. Genre, tags, collections, and usage are optional; collections are shared. Usage classification is multi-value: one media asset may be related to multiple controlled usage types through a many-to-many relationship.

Consequences: Conservative concurrency and server-side validation. Upload must not require manual classification. Do not require FFmpeg unless separately approved. Usage values should be managed as a controlled vocabulary rather than arbitrary free text.
