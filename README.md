# QuickFlick DCF

Docker Compose Fleet configuration for QuickFlick deployment.

## Services

| Service | Description |
|---------|-------------|
| mongodb | MongoDB 7.0 single-node replica set (supports transactions) |
| backend | QuickFlick Backend API |
| admin | QuickFlick Admin Panel |
| frontend | QuickFlick Customer PWA |
| mongo-express | MongoDB admin UI — **staging only** (removed from prod, audit 2026-12-11) |
| redis | Cache/session store |
| osrm | Self-hosted OSRM router (MLD) |
| mongo-backup | Nightly mongodump + uploads tarball, 7-day retention — **prod only** |

## Branches

- `main` → production compose (`docker-compose.main.yml`)
- `staging` → staging compose (`docker-compose.staging.yml`)

## MongoDB Replica Set

MongoDB runs as a **single-node replica set** (`rs0`) to support multi-document transactions.

The `mongodb` service starts with:
```
command: ["--replSet", "rs0", "--bind_ip_all", "--keyFile", "/data/db/mongo-keyfile"]
```

### ⚠️ Important: MONGO_URI must include `replicaSet=rs0`

```
MONGO_URI=mongodb://admin:password@mongodb:27017/quickflick?authSource=admin&replicaSet=rs0
```

Without `&replicaSet=rs0`, Mongoose will not use transactions and you'll get the error:
`Transaction numbers are only allowed on a replica set member or mongos`

## Manual Replica Set Setup (one-time)

The replica set must be **initiated once** after the stack first starts. This is a manual step — there is no auto-init container.

### Step 1: Deploy the stack

In Portainer → Stacks → quickflick → Editor, update the compose content, then click "Update the stack".

### Step 2: Generate the keyfile (first time only)

The `--keyFile` flag requires a keyfile to exist. On first deploy, create it inside the container:

```bash
docker exec -it quickflick-mongodb-1 bash -c "openssl rand -base64 756 > /data/db/mongo-keyfile && chmod 400 /data/db/mongo-keyfile && chown 999:999 /data/db/mongo-keyfile"
```

> **Note:** If the container fails to start with `security.keyFile is required when authorization is enabled with replica sets`, the keyfile is missing. Create it, then restart the container.

### Step 3: Initiate the replica set

```bash
docker exec -it quickflick-mongodb-1 mongosh -u admin -p YOUR_PASSWORD --authenticationDatabase admin --eval "rs.initiate({_id: 'rs0', members: [{_id: 0, host: 'localhost:27017'}]})"
```

### Step 4: Verify

```bash
docker exec -it quickflick-mongodb-1 mongosh -u admin -p YOUR_PASSWORD --authenticationDatabase admin --eval "rs.status().members[0].stateStr"
```

Should return `PRIMARY`.

### Step 5: Restart the backend

After the replica set is PRIMARY, restart the backend container so it reconnects with the replica set connection string.

## Notes

- All env vars come from `stack.env` / Portainer env vars — no `environment:` blocks in compose (except the authoritative prod/staging overrides documented in each compose file)
- Backend listens on port 3000 (set via `PORT` env var)
- Mongo Express available on port 8081 via NPM (staging only)
- The replica set initiation is **manual** — run it once after first deploy

## Backups & restore drill (prod)

The `mongo-backup` service (prod compose) runs nightly at **03:30 IST**:
- `mongodump --gzip` of the whole DB → `/backup/qf_YYYYMMDD_HHMM.gz`
- `tar.gz` of the `backend_uploads` volume → `/backup/uploads_YYYYMMDD_HHMM.tar.gz`
- Retention: newest 7 of each; failures are logged to the container log (`docker logs quickflick-mongo-backup-1`).

The backups land on the `mongo_backup` volume on the host. **Copy them off-host** (rclone to S3/GDrive, or a host cron + rsync) — a backup on the same disk as the data is not a backup. Example host cron:
```bash
# /etc/cron.d/qf-backup-sync — 04:30 IST daily
30 4 * * * root rsync -a /var/lib/docker/volumes/quickflick_mongo_backup/_data/ /mnt/backups/quickflick/
```

Restore drill (run quarterly — a backup you haven't restored is a hope):
```bash
# 1. Stop the backend so it isn't writing during restore
docker stop quickflick-backend-1
# 2. Restore the DB from the chosen archive
docker exec -i quickflick-mongodb-1 mongorestore --uri "mongodb://admin:PASS@localhost:27017/?authSource=admin" \
  --gzip --archive --drop < /backups/qf_YYYYMMDD_HHMM.gz   # host-side path
# 3. Restore uploads
docker run --rm -v quickflick_backend_uploads:/uploads -v /backups:/backups alpine \
  sh -c 'rm -rf /uploads/* && tar -xzf /backups/uploads_YYYYMMDD_HHMM.tar.gz -C /uploads'
# 4. Start the backend and verify with GET /health-check
```

## Production env checklist (before prod traffic)

| Var | Required | Notes |
|-----|----------|-------|
| `NODE_ENV` | `production` | `ENABLE_DEV_OTP` must be UNSET |
| `MONGO_URI` | ✓ | with `&replicaSet=rs0` |
| `JWT_KEY` | ✓ | 32+ random chars; rotate if ever committed |
| `PII_ENCRYPTION_KEY` | ✓ | `openssl rand -hex 32` |
| `TWILIO_ACCOUNT_SID` / `TWILIO_AUTH_TOKEN` / `TWILIO_VERIFY_SERVICE_SID` | ✓ | send-otp 503s without them (fail-closed) |
| `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` | ✓ | `npx web-push generate-vapid-keys` |
| `TRUST_PROXY` | `1` | forced in compose |
| `ROUTING_BASE_URL` | `http://osrm:3000/route/v1/driving` | forced in compose |
| `FRONTEND_URL` / `ADMIN_FRONTEND_URL` | ✓ | exact origins, no trailing slash |
| `QF_GSTIN` / `QF_HSN_DEFAULT` | ✓ | real values; empty omits the GSTIN line |
| `ENABLE_BACKGROUND_JOBS` | `true` | BullMQ + crons |
| `SENTRY_DSN` | recommended | |

Also before launch: delete the seeded admin accounts (`9999999999`, `7777777777`, `6666666666`) from the prod DB and recreate the real ops admins with strong passwords + 2FA.