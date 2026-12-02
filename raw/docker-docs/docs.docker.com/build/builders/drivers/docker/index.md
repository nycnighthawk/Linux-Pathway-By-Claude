---
{"title": "Docker driver", "url": "https://docs.docker.com/build/builders/drivers/docker/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# The Docker driver is used by buildx by default
docker buildx build .
```

It\'s not possible to configure which BuildKit version to use, or to pass any additional BuildKit parameters to a builder using the Docker driver. The BuildKit version and parameters are preset by the Docker Engine internally.

If you need additional configuration and flexibility, consider using the [Docker container driver](https://docs.docker.com/build/builders/drivers/docker-container/) .

## [Further reading](#further-reading) {#further-reading .flex .items-center .gap-2}

For more information on the Docker driver, see the [buildx reference](/reference/cli/docker/buildx/create/#driver) .
