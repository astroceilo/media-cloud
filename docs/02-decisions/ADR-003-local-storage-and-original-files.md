# ADR-003: Local Storage and Original Files

Status: Accepted for MVP.

Decision: Store original audio/video on hosting filesystem. No
transcoding or re-encoding in MVP. Provide public HTTPS URLs.

Consequences: Respect hosting size/concurrency limits. Anyone with a
public URL may access the file. External storage and media processing
are deferred.
