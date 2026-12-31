## Usage

Internal tools and automations, one independent project per folder.

## Structure

```
sharepoint
├── .github
│   └── workflows
└── cvgen
```

- **workflows** - a change under `cvgen` on `main` builds its Docker image and publishes it as `ghcr.io/therepos/cvgen:latest`.
- **cvgen** - makes CVs and Annex E forms from a database of staff and projects, through a web page, in Docker.

## cvgen

- **Address** - the compose file serves it at `http://<host-ip>:3029`.
- **Login** - one account: `admin` unless `CVGEN_USERNAME` is set, with the password from `CVGEN_PASSWORD` in `.env`.
- **Data** - everything is in `/mnt/sec/apps/cvgen`; the database to back up is `data/personnel.db`.
- **Update** - pull the new image and start it again: `docker compose pull && docker compose up -d`.

## References

- [cvgen](cvgen/README.md)
