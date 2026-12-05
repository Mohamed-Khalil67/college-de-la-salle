# Backup container: the PostgreSQL client tools (same version as the db service) plus age, to encrypt each dump
# when BACKUP_AGE_RECIPIENT is set. Keep the base image identical to the db service in deploy/compose.yaml.
FROM postgres:18.7@sha256:64c8b0d31e4ab6ea665e8426ea406a94bf52de3c05b3a4a8bf713704eefa9328
RUN apt-get update \
 && apt-get install -y --no-install-recommends age \
 && rm -rf /var/lib/apt/lists/* \
 && age --version
COPY backup.sh /backup.sh
ENTRYPOINT ["/bin/sh", "/backup.sh"]
