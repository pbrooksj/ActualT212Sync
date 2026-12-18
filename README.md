# ActualT212Sync

## What?

An script to sync the total balance of a Trading 212 account with ActualBudget. By far not my finest work, but it's good enough for me.

## Usage

There is an included Dockerfile, which is published to GHCR, or you can build locally if you prefer using the included compose file.

This docker compose should be all that you need to run & configure ActualT212Sync:

```yaml
services:
  actual-t212:
    image: ghcr.io/pbrooksj/actualt212sync:main
    container_name: ActualT212Sync
    restart: unless-stopped
    environment:
      - ACTUAL_URL=https://example.com
      - ACTUAL_PASSWORD=XYZ
      - ACTUAL_SYNC_ID=XYZ
      - ACTUAL_ACCOUNT_NAME=XYZ
      - T212_API_KEY=XYZ
      - T212_API_SECRET=XYZ
      - CRON_SCHEDULE=0 23 * * *
      - TZ=UTC
```

You can create an API key from your Trading 212 account settings page, the only permission needed is "Account data".
