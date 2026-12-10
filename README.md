# Mealie

Docker Compose deployment of [Mealie](https://github.com/mealie-recipes/mealie), using PostgreSQL as the database, Traefik as a reverse proxy, and Authentik for OpenID Connect authentication.

## Requirements

- Docker Engine
- Docker Compose plugin
- Mealie container image
- PostgreSQL 17
- Traefik deployment
- Authentik deployment
- External Docker network named `proxy`
- DNS record pointing `mealie.gitmus.dk` to the server
- Provisioned secrets for PostgreSQL, SMTP, and Authentik using [docker-secrets-manager](https://github.com/Koster401/docker-secrets-manager)

## Access

| Setting | Value |
|---|---|
| Application URL | [https://mealie.gitmus.dk](https://mealie.gitmus.dk) |
| Internal application port | 9000 |
| Traefik entrypoints | `http-external`, `https-external` |
| Database | PostgreSQL |
| Database port | 5432 |
| Timezone | Europe/Copenhagen |
| Authentication | Authentik (OIDC) |

Traefik handles incoming HTTP and HTTPS traffic. The application is accessed through the `proxy` Docker network.

No host ports are published when using Traefik exclusively.

## Configuration

| Variable | Value |
|---|---|
| ALLOW_SIGNUP | `false` |
| PUID | 1000 |
| PGID | 1000 |
| TZ | Europe/Copenhagen |
| BASE_URL | `https://mealie.gitmus.dk` |
| DB_ENGINE | postgres |
| POSTGRES_SERVER | `postgres` |
| POSTGRES_PORT | 5432 |
| POSTGRES_DB | `mealie` |

## Secrets

Secrets are stored outside the Git repository under:

```text
/etc/docker-secrets/mealie/
```

| Compose secret | Host path |
|---|---|
| `smtp-user` | `/etc/docker-secrets/mealie/smtp-user` |
| `smtp-host` | `/etc/docker-secrets/mealie/smtp-host` |
| `smtp-password` | `/etc/docker-secrets/mealie/smtp-password` |
| `postgres-user` | `/etc/docker-secrets/mealie/postgres-user` |
| `postgres-password` | `/etc/docker-secrets/mealie/postgres-password` |
| `oidc-client-secret` | `/etc/docker-secrets/mealie/oidc-client-secret` |

The secrets are mounted inside the containers under `/run/secrets/`.

Mealie uses its `_FILE` environment variable convention to read supported secrets, including SMTP credentials, PostgreSQL credentials, and the OIDC client secret.

The PostgreSQL container uses `POSTGRES_USER_FILE` and `POSTGRES_PASSWORD_FILE` to initialize the database.

The service needs access to the secrets and it is therefore important that the following commands are run after secret provisioning

```bash
sudo chown 1000:1000 /etc/docker-secrets/mealie/*
sudo chmod 400 /etc/docker-secrets/mealie/*
```

Provision the secrets using the Bitwarden provisioning utility:

oidc-configuration-url example

```bash
provision-bw-secret mealie mealie-oidc-configuration-url oidc-configuration-url
```

Never commit secret files or secret values to this repository.

## Traefik

The service uses the external Docker network:

```text
proxy
```

Traefik routes requests based on the hostname:

```text
mealie.gitmus.dk
```

The HTTP router redirects requests to HTTPS. The HTTPS router forwards traffic to the container on port 9000.

Traefik is responsible for TLS termination and certificate management.

The service also uses a rate-limit middleware.

## Authentication – Authentik

Mealie uses Authentik as its OpenID Connect provider.

The Authentik provider must have the `email`, `profile`, and `openid` scopes configured.

A custom `email` scope mapping is used to provide the required email verification claim:

```python
return {
    "email": request.user.email,
    "email_verified": True,
}
```

The custom mapping must be assigned to the Mealie OAuth2/OIDC provider.

Only assert `email_verified: True` if email addresses are independently verified by Authentik.

## Networking

The deployment uses two Docker networks:

| Network | Purpose |
|---|---|
| `proxy` | Communication between Traefik and Mealie |
| `mealie_internal` | Private communication between Mealie and PostgreSQL |

The `mealie_internal` network is configured as an internal network and is not exposed externally.

## Persistent storage

Application and database data are stored outside this Git repository.

| Host path | Container path | Purpose |
|---|---|---|
| `/opt/mealie/data/mealie-data` | `/app/data` | Mealie application data |
| `/opt/mealie/data/mealie-pgdata` | `/var/lib/postgresql/data` | PostgreSQL database |

These directories must exist and have appropriate permissions for the containers.

## Deployment

Validate the Compose configuration:

```bash
docker compose config -q
```

Start or update the service:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

## Logs

Follow application logs:

```bash
docker compose logs -f mealie
```

Follow PostgreSQL logs:

```bash
docker compose logs -f postgres
```

Follow all service logs:

```bash
docker compose logs -f
```

## Stop

Stop and remove the containers:

```bash
docker compose down
```

Persistent application data, database files, and provisioned secrets are retained.

## Security

- Secrets are stored outside the Git repository under `/etc/docker-secrets/`.
- Application and database data are stored outside the Git repository under `/opt/mealie/`.
- PostgreSQL is isolated on the private `mealie_internal` network.
- Traefik provides the external HTTPS endpoint.
- No host ports are published when accessed exclusively through Traefik.
- Authentik handles external user authentication.
- Never commit credentials, secret files, or database data to Git.