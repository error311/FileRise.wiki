# ONLYOFFICE integration

FileRise can open and edit Office documents using a self-hosted ONLYOFFICE Document Server. This is optional and ACL-aware.

Supported:
- Edit: DOCX, XLSX, PPTX
- View: ODT, ODS, ODP, PDF

---

## Quick setup

1. In FileRise: **Admin → ONLYOFFICE**
2. Configure:
   - Enable ONLYOFFICE
   - Document Server origin (e.g. `https://docs.example.com`)
   - JWT secret (shared with your Document Server)
   - Optional: Public origin (if callbacks must use a different public URL)
3. Use **Run tests** in the admin panel to validate connectivity.

---

## Content-Security-Policy (CSP)

ONLYOFFICE requires additional CSP rules. The admin panel provides a copy-ready CSP snippet for Apache/Nginx. Use that snippet instead of hard-coding values here.

---

## HTTPS note

If FileRise is served over HTTPS, your Document Server must also be HTTPS to avoid mixed-content blocks.

---

## Encrypted folders

ONLYOFFICE is disabled inside encrypted-at-rest folders by design.

---

## Advanced (optional)

You can lock ONLYOFFICE settings in `config/config.php` by defining:

- `ONLYOFFICE_ENABLED`
- `ONLYOFFICE_DOCS_ORIGIN`
- `ONLYOFFICE_JWT_SECRET`
- `ONLYOFFICE_PUBLIC_ORIGIN`

When any of these are defined, the admin UI reflects the locked values.
