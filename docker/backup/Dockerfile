# Backup sidecar: pg_dump (matching PostgreSQL major version) + restic → SFTP backup target.
FROM postgres:16-alpine@sha256:e7642ac3e515e24afb33f63eb6a21f3326e4c0ae6110129f5ef206ee48502c93

RUN apk add --no-cache restic openssh-client curl tzdata

COPY --chmod=0755 backup.sh restore.sh check.sh entrypoint.sh /usr/local/bin/

ENV TZ=Europe/Zurich \
    BACKUP_CRON="30 2 * * *" \
    CHECK_CRON="15 4 * * 0" \
    RESTIC_CACHE_DIR=/var/cache/restic

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
