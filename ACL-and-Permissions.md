# ACL and Permissions Model

FileRise uses per-folder ACLs that are enforced consistently across the web UI, API, and WebDAV.

---

## Roles and scopes

- **Admin**: full access and configuration rights.
- **Standard user**: access is governed by per-folder ACLs and user flags.

User flags used by the app:

- **Folder-only**: limits the user to their personal folder (usually `/uploads/<username>`).
- **Read-only**: blocks write actions (upload/edit/rename/delete/move/copy).
- **Disable upload**: blocks uploads but can still allow non-upload actions depending on ACLs.

---

## Folder ACLs

Per-folder ACLs control what a user can do inside each folder. The UI exposes common capabilities such as:

- View (own/all)
- Upload
- Create
- Edit
- Rename
- Move / Copy
- Delete
- Extract
- Share

Folder ACLs are inherited by default. Admins can override or disable inheritance as needed.

---

## Permission details (current behavior)

These are the practical rules the app enforces today:

### Quick rules

- **Owner/Manage** is the umbrella grant for a folder. If a user is an owner, they can do everything in that folder (subject to account flags and source read-only).
- **Write** is a bundle: create files, upload, edit, rename, copy, delete, extract. It does **not** include move or share.
- **Move** and **Create folder** are owner-only right now.
- **Share folder** requires `share` **plus** full view (`read`), not `view own`.

### Action map (minimum non-owner grants)

| Action | Minimum ACL | Notes |
|--------|-------------|-------|
| View (all) | `read` | Owner also works. |
| View (own) | `read_own` | Upload auto-adds `read_own` if view isn’t set. |
| Upload | `upload` | `write` also works. |
| Create file | `create` | `write` also works. |
| Create folder | — | Owner only. |
| Edit | `edit` | `write` also works. |
| Rename | `rename` | `write` also works. |
| Copy | `copy` | `write` also works. |
| Delete | `delete` | `write` also works. |
| Extract | `extract` | `write` also works. |
| Move (files/folders) | — | Owner on the folder or any ancestor. |
| Share file | `share` | Owner also works. |
| Share folder | `share` + `read` | Owner also works; `view own` isn’t enough. |

Notes:

- Account-level flags (Read-only / Disable upload / Folder-only) and source read-only still apply even if ACLs allow an action.
- The `share_file` / `share_folder` toggles are stored but sharing is currently controlled by `share`.

---

## WebDAV behavior

WebDAV uses the same ACLs as the UI. If a user cannot perform an action in the UI, the same action is blocked over WebDAV.

---

## Shares and encrypted folders

- Share links respect ACLs.
- Encrypted-at-rest folders disable WebDAV, sharing, ZIP create/extract, and ONLYOFFICE by design.

---

## Pro groups

In Pro, user groups can be granted folder ACLs. Group permissions are additive and do not reduce existing user access.

If OIDC group mapping is enabled, group membership can be synced automatically from your IdP.

---

## Tips

- Start with a narrow ACL set and add capabilities as needed.
- For help debugging access, confirm folder inheritance and any user flags first.
