---
{"title": "Collect Docker metrics with Prometheus", "url": "https://docs.docker.com/engine/daemon/prometheus/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
    monitor: "codelab-monitor"

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first.rules"
  # - "second.rules"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: prometheus

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ["localhost:9090"]

  - job_name: docker
      # metrics_path defaults to '/metrics'
      # scheme defaults to 'http'.

    static_configs:
      - targets: ["host.docker.internal:9323"]
```

### [Run Prometheus in a container](#run-prometheus-in-a-container) {#run-prometheus-in-a-container .flex .items-center .gap-2}

Next, start a Prometheus container using this configuration.

``` {.chroma tabindex="0"}
$ docker run --name my-prometheus \
    --mount type=bind,source=/tmp/prometheus.yml,destination=/etc/prometheus/prometheus.yml \
    -p 9090:9090 \
    --add-host host.docker.internal=host-gateway \
    prom/prometheus
```

If you\'re using Docker Desktop, the `--add-host` flag is optional. This flag makes sure that the host\'s internal IP gets exposed to the Prometheus container. Docker Desktop does this by default. The host IP is exposed as the `host.docker.internal` hostname. This matches the configuration defined in `prometheus.yml` in the previous step.

### [Open the Prometheus Dashboard](#open-the-prometheus-dashboard) {#open-the-prometheus-dashboard .flex .items-center .gap-2}

Verify that the Docker target is listed at `http://localhost:9090/targets/`.

[](https://docs.docker.com/engine/daemon/images/prometheus-targets.webp)

> Note
>
> You can\'t access the endpoint URLs on this page directly if you use Docker Desktop.

### [Use Prometheus](#use-prometheus) {#use-prometheus .flex .items-center .gap-2}

Create a graph. Select the **Graphs** link in the Prometheus UI. Choose a metric from the combo box to the right of the **Execute** button, and click **Execute**. The screenshot below shows the graph for `engine_daemon_network_actions_seconds_count`.

[](https://docs.docker.com/engine/daemon/images/prometheus-graph_idle.webp)

The graph shows a pretty idle Docker instance, unless you\'re already running active workloads on your system.

To make the graph more interesting, run a container that uses some network actions by starting downloading some packages using a package manager:

``` {.chroma tabindex="0"}
$ docker run --rm alpine apk add git make musl-dev go
```

Wait a few seconds (the default scrape interval is 15 seconds) and reload your graph. You should see an uptick in the graph, showing the increased network traffic caused by the container you just ran.

[](https://docs.docker.com/engine/daemon/images/prometheus-graph_load.webp)

## [Next steps](#next-steps) {#next-steps .flex .items-center .gap-2}

The example provided here shows how to run Prometheus as a container on your local system. In practice, you\'ll probably be running Prometheus on another system or as a cloud service somewhere. You can set up the Docker daemon as a Prometheus target in such contexts too. Configure the `metrics-addr` of the daemon and add the address of the daemon as a scrape endpoint in your Prometheus configuration.

``` {.chroma tabindex="0"}
- job_name: docker
  static_configs:
    - targets: ["docker.daemon.example:PORT"]
```

For more information about Prometheus, refer to the [Prometheus documentation](https://prometheus.io/docs/introduction/overview/)
