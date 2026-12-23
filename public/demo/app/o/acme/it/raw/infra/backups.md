---
owner: Hugo Bernard
verified: 2026-12-18
review_every: 1y
verified_sha256: 7864d18437ace4c6e3a3f12b3199f9e760b41fa273aa2b333d683ebc17bafb8e
---
# Backups

- **Virtual machines:** vzdump every night at 2 a.m., kept for 14 days.
- **PostgreSQL databases:** pg_dump every 6 hours, copied off-site to our backup provider.
- **File shares:** NAS snapshots every hour, kept for 7 days.
- **GitLab:** built-in backup every night at 3 a.m., copied off-site with the databases.
- **Restoring:** see the [restore procedure](../procedures/restore.md).

A restore drill takes place every quarter; the last one is logged in the
[restore procedure](../procedures/restore.md).
