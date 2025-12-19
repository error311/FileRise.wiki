# Kubernetes / k8s deployment

FileRise runs cleanly on Kubernetes. The container requires persistent storage and the same environment variables as the Docker examples.

FileRise is **reverse-proxy aware** and supports running under a subpath (e.g. `/files`) when configured correctly.

---

## 1. Volumes / PVCs

FileRise expects the following writable paths:

- `/var/www/uploads` – user files (and encrypted data, if enabled)
- `/var/www/users` – users, auth state, and Pro license data
- `/var/www/metadata` – tags, search index, share links, encryption metadata, etc.

In Kubernetes, these are typically backed by PVCs:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: filerise-uploads
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 200Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: filerise-users
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: filerise-metadata
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 5Gi
```

> 💡 If you enable **folder-level encryption at rest**, both `/uploads` and `/metadata` must be backed up together. Losing either will make encrypted data unrecoverable.

---

## 2. Deployment example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: filerise
spec:
  replicas: 1
  selector:
    matchLabels:
      app: filerise
  template:
    metadata:
      labels:
        app: filerise
    spec:
      containers:
        - name: filerise
          image: error311/filerise-docker:latest
          ports:
            - containerPort: 80
          env:
            - name: TIMEZONE
              value: "America/New_York"
            - name: TOTAL_UPLOAD_SIZE
              value: "10G"
            - name: SECURE
              value: "false"
            - name: PERSISTENT_TOKENS_KEY
              value: "change_me"
            - name: SCAN_ON_START
              value: "true"      # index existing files on first run
            - name: CHOWN_ON_START
              value: "true"      # fix ownership on first run
            # Recommended when behind proxies / subpaths:
            # - name: FR_PUBLISHED_URL
            #   value: "https://example.com/files"
          volumeMounts:
            - name: uploads
              mountPath: /var/www/uploads
            - name: users
              mountPath: /var/www/users
            - name: metadata
              mountPath: /var/www/metadata
      volumes:
        - name: uploads
          persistentVolumeClaim:
            claimName: filerise-uploads
        - name: users
          persistentVolumeClaim:
            claimName: filerise-users
        - name: metadata
          persistentVolumeClaim:
            claimName: filerise-metadata
```

---

## 3. Ingress / reverse proxy notes (important)

### Subpath deployments (e.g. `/files`)

For Traefik/Kubernetes, the recommended pattern is:

- Route `/files` at the edge (IngressRoute `PathPrefix(`/files`)`)
- **Strip the `/files` prefix before forwarding to the FileRise service** so the container receives requests at `/`
- Preserve the external base path using `X-Forwarded-Prefix` (Traefik sets this automatically when using StripPrefix)
- Set `FR_PUBLISHED_URL` so share links / redirects use the correct public URL

✅ Works:
- `PathPrefix("/files")` + `StripPrefix("/files")` middleware

❌ Don’t:
- Forward `/files/...` to the container without stripping (you’ll see Apache 404 on `/files/`)

Example:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: filerise-strip-files
  namespace: filerise
spec:
  stripPrefix:
    prefixes:
      - /files
---
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: filerise
  namespace: filerise
spec:
  entryPoints:
    - https
  routes:
    - match: Host(`example.com`) && PathPrefix(`/files`)
      kind: Rule
      middlewares:
        - name: filerise-strip-files
      services:
        - name: filerise
          port: 8080
  tls:
    secretName: example-tls
```

Recommended:

```yaml
- name: FR_PUBLISHED_URL
  value: "https://example.com/files"
```

#### Quick troubleshooting

If you see Apache logs like this inside the FileRise pod:

```
"GET /files/ HTTP/1.1" 404 ...
```

…it means the prefix is **not** being stripped before the request reaches the container. Add the Traefik `StripPrefix` middleware.

---

## 4. Encryption at rest (k8s considerations)

If you enable **folder-level encryption at rest**:

- Encryption keys are stored in `/metadata`
- Encrypted file contents live in `/uploads`
- **Backups must include both PVCs together**
- Losing the encryption key makes encrypted data unrecoverable

⚠️ Encrypted folders intentionally disable:
- WebDAV
- File/folder sharing
- ZIP create/extract
- OnlyOffice editing

This is expected and enforced for safety.

---

## 5. Operational tips

- **Use a dedicated uploads directory / PVC**  
  Avoid pointing `/uploads` at the root of a massive shared filesystem. This keeps scans and permission fixes scoped.

- **First run vs restarts**
  - First run: `SCAN_ON_START="true"`
  - Normal restarts: set `SCAN_ON_START="false"`
  - `CHOWN_ON_START` is helpful initially; disable once ownership is correct

- **Single replica recommended**
  FileRise currently assumes a single active instance.  
  Multiple replicas would require shared sessions and additional coordination.
