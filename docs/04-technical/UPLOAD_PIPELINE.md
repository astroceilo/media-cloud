# Upload Pipeline

## MVP

Accept audio/video, preserve original bytes, store on hosting
filesystem, create MySQL metadata record, and return a public HTTPS URL.
No transcoding, re-encoding, waveform generation, or trimming.

``` mermaid
flowchart TD
  A[Select files] --> B[Client queue]
  B --> C[Upload request]
  C --> D[Authenticate and authorize]
  D --> E[Validate size/type/content]
  E -->|Invalid| X[Per-file error]
  E -->|Valid| F[Generate unique filename]
  F --> G[Store original]
  G --> H[Best-effort metadata extraction]
  H --> I[Create DB record]
  I --> J[Write activity log]
  J --> K[Return public URL]
```

## Validation

Use explicit audio/video allowlists. Validate detected MIME/content,
extension, and size on server. Never trust browser MIME or original
filename. Reject executable formats. Generate unique stored names.

## Multiple upload

Each file has independent `queued`, `uploading`, `completed`, `failed`,
or `cancelled` state. One failure must not invalidate successful files.
Retry only failed files. Limit simultaneous uploads conservatively. The
library remains usable during uploads. Resumable/chunked upload is not
assumed.

## Consistency

Filesystem and database are not one atomic transaction. If DB insert
fails after storage, attempt cleanup and log failures. Soft delete must
not remove the physical file. Permanent deletion must handle missing
files and partial failure.

## Public URL

Build URL from configured base URL plus stored relative path. Do not
hardcode domain in controllers or records. Example:
`https://media.temuhari.com/uploads/audio/generated-name.mp3`. Final
path and document-root arrangement must be verified on Hostinger.

## Metadata

Best-effort only. Audio may expose title, artist, album, genre,
duration, bitrate, sample rate, artwork. Video may expose duration,
dimensions, codec, frame rate, bitrate, container. Missing metadata
never blocks upload. Select a PHP-compatible library after verifying
extensions/resource cost; do not assume FFmpeg exists.

## Infrastructure limits

Effective maximum is constrained by PHP `upload_max_filesize`,
`post_max_size`, execution time, memory, web-server body limits, disk
quota, and inodes. App settings cannot exceed lower infrastructure
limits.
