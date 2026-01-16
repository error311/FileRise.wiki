# Features

FileRise is a self-hosted web file manager built for speed, strong ACLs, and zero-database simplicity. Below is a current overview of core and Pro features.

## Core highlights

- Self-hosted "cloud drive" with no external database
- Drag-and-drop uploads with chunked, resumable transfers
- Dual-pane file manager and keyboard shortcuts for power users
- Responsive UI with dark/light mode, inline previews, and a built-in text editor
- Tags, search, and Trash with restore
- Per-folder ACLs enforced consistently across the UI, API, and WebDAV
- Optional folder-level encryption at rest (see notes below)
- Optional ClamAV upload scanning
- OIDC SSO (Auth0, Authentik, Keycloak, etc.) and TOTP 2FA

## Sharing and access

- File and folder share links with expiration and optional password
- Share links and portals respect ACLs and published URL settings
- Folder-only users are scoped to their subfolder in the UI and WebDAV

## WebDAV and API

- WebDAV endpoint (`/webdav.php`) for native mounts or tools like rclone
- OpenAPI spec served from `api.php?spec=1` (requires login)
- Redoc API UI at `api.php`
- `openapi.json.dist` shipped in the repo for offline tooling

## Optional integrations

- ONLYOFFICE Document Server for DOCX/XLSX/PPTX editing (ODT/ODS/ODP + PDF view)
- FFmpeg for video thumbnails (configurable path)
- ClamAV upload scanning (Core) with Pro virus log

## Deployment and performance

- Reverse-proxy and subpath aware (`FR_PUBLISHED_URL`, `FR_BASE_PATH`)
- Works behind Nginx, Traefik, Caddy, Apache
- Tested with very large folder trees

## Encryption at rest (optional)

- Encrypts entire folders (and descendants) on disk using libsodium
- Encrypted folders disable WebDAV, sharing, ZIP create/extract, and ONLYOFFICE
- Requires a master key (`FR_ENCRYPTION_MASTER_KEY` or metadata key file)

## FileRise Pro

Pro adds advanced collaboration and storage features:

- User groups with ACL inheritance
- Client upload portals and branding options
- Audit logs with filters and CSV export
- Global search across files, folders, users, and permissions
- Storage explorer (ncdu-style)
- Multi-storage Sources (S3-compatible, SMB/CIFS, SFTP, FTP, WebDAV, Google Drive)

See [filerise.net](https://filerise.net) for Pro details.
