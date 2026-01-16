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

The checks below reflect how FileRise enforces actions today:

- **Owners/Manage**: full access for the folder; required for moving items and creating subfolders. Owner on a parent folder also allows moving descendants.
- **View (all)**: requires `read` (or Owner).
- **View (own)**: requires `read_own`; allows seeing only your own uploads. Upload without View auto-enables View (own).
- **Write**: grants create, upload, edit, rename, copy, delete, and extract. Does not grant move or share.
- **Create (files)**: owners OR `create` OR `write`.
- **Create folder**: owners only.
- **Upload**: owners OR `upload` OR `write`.
- **Edit**: owners OR `edit` OR `write`.
- **Rename**: owners OR `rename` OR `write`.
- **Copy**: owners OR `copy` OR `write`.
- **Move (files/folders)**: owners on the folder or any ancestor. The `move` toggle does not currently grant move by itself.
- **Delete**: owners OR `delete` OR `write`.
- **Extract**: owners OR `extract` OR `write`.
- **Share file**: owners OR `share` (the `share_file` toggle is stored but sharing requires `share` today).
- **Share folder**: `share` plus full view (`read` or owner). `view own` is not sufficient (`share_folder` alone does not grant sharing).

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
