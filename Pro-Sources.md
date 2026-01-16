# Pro Sources (multi-storage)

FileRise Pro adds **Sources**, which let you connect multiple storage backends and switch between them in the UI.

Supported sources:
- Additional local paths
- S3-compatible (AWS S3, MinIO, Wasabi, Backblaze B2 S3)
- SMB/CIFS
- SFTP and FTP
- WebDAV (Nextcloud / ownCloud / FileRise)
- Google Drive

---

## Quick setup

1. Open **Admin → Sources**.
2. Click **Add source** and choose a type.
3. Enter connection details and click **Test**.
4. Save when the test passes.

Each source has its own root and trash behavior. ACLs are enforced per source.

---

## Search Everywhere

If Pro Search is enabled, FileRise can search across all sources and return results incrementally.

---

## Tips

- Start with read-only credentials to validate connectivity.
- Avoid huge per-request listings for slow remote backends.
- Use the Test button to catch SSL/credential issues early.
