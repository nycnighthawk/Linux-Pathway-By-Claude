---
{"title": "OpenTelemetry support", "url": "https://docs.docker.com/build/debug/opentelemetry/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

Both Buildx and BuildKit support [OpenTelemetry](https://opentelemetry.io/) .

To capture the trace to [Jaeger](https://github.com/jaegertracing/jaeger) , set `JAEGER_TRACE` environment variable to the collection address using a `driver-opt`.

First create a Jaeger container:

``` {.chroma tabindex="0"}
$ docker run -d --name jaeger -p "6831:6831/udp" -p "16686:16686" --restart unless-stopped jaegertracing/all-in-one
```

Then [create a `docker-container` builder](https://docs.docker.com/build/builders/drivers/docker-container/) that will use the Jaeger instance via the `JAEGER_TRACE` environment variable:

``` {.chroma tabindex="0"}
$ docker buildx create --use \
  --name mybuilder \
  --driver docker-container \
  --driver-opt "network=host" \
  --driver-opt "env.JAEGER_TRACE=localhost:6831"
```

Boot and [inspect `mybuilder`](/reference/cli/docker/buildx/inspect/) :

``` {.chroma tabindex="0"}
$ docker buildx inspect --bootstrap
```

Buildx commands should be traced at `http://127.0.0.1:16686/`:

[](https://docs.docker.com/build/images/opentelemetry.png)
