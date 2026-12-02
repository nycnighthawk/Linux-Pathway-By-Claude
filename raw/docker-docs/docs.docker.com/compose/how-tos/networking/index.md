---
{"title": "Networking in Compose", "url": "https://docs.docker.com/compose/how-tos/networking/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Which host port maps to container port 5432 on db?
$ docker compose port db 5432
# Output: 0.0.0.0:8001
```

This is especially useful when using dynamic port mapping, where the host port changes on every `docker compose up`:

``` {.chroma tabindex="0"}
services:
  web:
    image: nginx
    ports:
      - "80"   # Docker assigns the host port dynamically
```

``` {.chroma tabindex="0"}
$ docker compose port web 80
# Output: 0.0.0.0:55432
```

When you scale a service, each replica gets its own dynamic port. Use `--index` to query a specific replica:

``` {.chroma tabindex="0"}
$ docker compose up -d --scale web=3

$ docker compose port --index=1 web 80   # Output: 0.0.0.0:55001
$ docker compose port --index=2 web 80   # Output: 0.0.0.0:55002
$ docker compose port --index=3 web 80   # Output: 0.0.0.0:55003
```

By default, `docker compose port` looks for TCP mappings. If a service exposes both TCP and UDP on the same port, use `--protocol`:

``` {.chroma tabindex="0"}
$ docker compose port --protocol=udp myservice 53
```

### [Verify network membership](#verify-network-membership) {#verify-network-membership .flex .items-center .gap-2}

To check which containers are attached to a network (useful when troubleshooting connectivity across external or custom networks):

``` {.chroma tabindex="0"}
$ docker network inspect <network-name>
```

### [Check connectivity](#check-connectivity) {#check-connectivity .flex .items-center .gap-2}

If the network membership looks correct but services still can\'t reach each other, test connectivity from inside a running container using `docker compose exec`.

## [Further reference information](#further-reference-information) {#further-reference-information .flex .items-center .gap-2}

For full details of the network configuration options available, see the following references:

-   [Top-level `networks` element](https://docs.docker.com/reference/compose-file/networks/)
-   [Service-level `networks` attribute](https://docs.docker.com/reference/compose-file/container-spec/#networks)
