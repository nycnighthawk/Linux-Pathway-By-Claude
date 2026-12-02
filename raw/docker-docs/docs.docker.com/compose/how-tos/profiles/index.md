---
{"title": "Using profiles with Compose", "url": "https://docs.docker.com/compose/how-tos/profiles/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Only start backend and db (no profiles involved)
$ docker compose up -d

# Run the db-migrations service without manually enabling the 'tools' profile
$ docker compose run db-migrations
```

In this example, `db-migrations` runs even though it is assigned to the tools profile, because it was explicitly targeted. The `db` service is also started automatically because it is listed in `depends_on`.

If the targeted service has dependencies that are also gated behind a profile, you must ensure those dependencies are either:

-   In the same profile
-   Started separately
-   Not assigned to any profile so are always enabled

> Tip
>
> A profiled service that you only ever start with `docker compose run`, such as `db-migrations` above, is often better expressed as a [job](https://docs.docker.com/compose/how-tos/jobs/) . Compose doesn\'t record whether that work succeeded once its container is removed, and nothing runs it on a schedule. A job keeps a run record with its exit code, and Docker Engine can fire it on a cron schedule. Jobs are experimental.

## [Stop application and services with specific profiles](#stop-application-and-services-with-specific-profiles) {#stop-application-and-services-with-specific-profiles .flex .items-center .gap-2}

As with starting specific profiles, you can use the `--profile` [command-line option](/reference/cli/docker/compose/#use--p-to-specify-a-project-name) or use the [`COMPOSE_PROFILES` environment variable](https://docs.docker.com/compose/how-tos/environment-variables/envvars/#compose_profiles) :

``` {.chroma tabindex="0"}
$ docker compose --profile debug down
```

``` {.chroma tabindex="0"}
$ COMPOSE_PROFILES=debug docker compose down
```

Both commands stop and remove services with the `debug` profile and services without a profile. In the following `compose.yaml` file, this stops the services `db`, `backend` and `phpmyadmin`.

``` {.chroma tabindex="0"}
services:
  frontend:
    image: frontend
    profiles: [frontend]

  phpmyadmin:
    image: phpmyadmin
    depends_on: [db]
    profiles: [debug]

  backend:
    image: backend

  db:
    image: mysql
```

if you only want to stop the `phpmyadmin` service, you can run

``` {.chroma tabindex="0"}
$ docker compose down phpmyadmin
```

or

``` {.chroma tabindex="0"}
$ docker compose stop phpmyadmin
```

> Note
>
> Running `docker compose down` only stops `backend` and `db`.

## [Reference information](#reference-information) {#reference-information .flex .items-center .gap-2}

[`profiles`](https://docs.docker.com/reference/compose-file/services/#profiles)
