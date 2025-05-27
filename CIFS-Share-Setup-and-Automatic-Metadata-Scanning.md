# 📂 CIFS Share Setup and Automatic Metadata Scanning

This guide explains how to mount a CIFS (SMB) share and enable automatic metadata scanning in FileRise.

---

## 1. Mount the CIFS Share on the Host

Mount the network share locally on the host machine **before** starting the Docker container:

```bash
sudo mkdir -p /mnt/cifs_share
sudo mount -t cifs //your-server/share /mnt/cifs_share \
  -o username=youruser,password=yourpass,uid=www-data,gid=www-data
```

Ensure `www-data` can read/write to the mounted directory.

---

## 2. Configure `docker-compose.yml`

Update your Docker Compose configuration to bind the mounted directory and enable scanning:

```yaml
services:
  filerise:
    image: your-filerise-image
    volumes:
      - /mnt/cifs_share:/var/www/uploads
    environment:
      - SCAN_ON_START=true
```

---

## 3. What Happens on Container Start

If `SCAN_ON_START=true` is set:
- FileRise runs the `scripts/scan_uploads.php` script
- It scans `/var/www/uploads`
- For any new files or folders, metadata is generated in `/var/www/metadata`
- Metadata includes:
  - `path`, `type`, `size`
  - `"user": "Imported"`
  - `"uploadDate":` current timestamp

---

## 🧠 Notes

- It’s fully CLI-triggered and safe to run repeatedly
- You can re-run the scanner manually with:

```bash
docker exec -it <container_name> php /var/www/scripts/scan_uploads.php
```
