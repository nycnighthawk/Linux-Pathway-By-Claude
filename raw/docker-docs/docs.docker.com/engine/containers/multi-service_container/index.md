---
{"title": "Run multiple processes in a container", "url": "https://docs.docker.com/engine/containers/multi-service_container/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Start the first process
./my_first_process &

# Start the second process
./my_second_process &

# Wait for any process to exit
wait -n

# Exit with status of process that exited first
exit $?
```

Next, the Dockerfile:

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
FROM ubuntu:latest
COPY --chmod=755 my_first_process my_first_process
COPY --chmod=755 my_second_process my_second_process
COPY --chmod=755 my_wrapper_script.sh my_wrapper_script.sh
CMD ./my_wrapper_script.sh
```

These examples use `COPY --chmod=755` to ensure the wrapper and the programs it invokes are executable, regardless of their permissions in the build context.

## [Use Bash job controls](#use-bash-job-controls) {#use-bash-job-controls .flex .items-center .gap-2}

If you have one main process that needs to start first and stay running but you temporarily need to run some other processes (perhaps to interact with the main process) then you can use bash\'s job control. First, the wrapper script:

``` {.chroma tabindex="0"}
#!/bin/bash

# turn on bash's job control
set -m

# Start the primary process and put it in the background
./my_main_process &

# Start the helper process
./my_helper_process

# the my_helper_process might need to know how to wait on the
# primary process to start before it does its work and returns

# now we bring the primary process back into the foreground
# and leave it there
fg %1
```

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
FROM ubuntu:latest
COPY --chmod=755 my_main_process my_main_process
COPY --chmod=755 my_helper_process my_helper_process
COPY --chmod=755 my_wrapper_script.sh my_wrapper_script.sh
CMD ./my_wrapper_script.sh
```

## [Use a process manager](#use-a-process-manager) {#use-a-process-manager .flex .items-center .gap-2}

Use a process manager like `supervisord`. This is more involved than the other options, as it requires you to bundle `supervisord` and its configuration into your image (or base your image on one that includes `supervisord`), along with the different applications it manages. Then you start `supervisord`, which manages your processes for you.

The following Dockerfile example shows this approach. The example assumes that these files exist at the root of the build context:

-   `supervisord.conf`
-   `my_first_process`
-   `my_second_process`

``` {.chroma tabindex="0"}
# syntax=docker/dockerfile:1
FROM ubuntu:latest
RUN apt-get update && apt-get install -y supervisor
RUN mkdir -p /var/log/supervisor
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf
COPY my_first_process my_first_process
COPY my_second_process my_second_process
CMD ["/usr/bin/supervisord"]
```

If you want to make sure both processes output their `stdout` and `stderr` to the container logs, you can add the following to the `supervisord.conf` file:

``` {.chroma tabindex="0"}
[supervisord]
nodaemon=true
logfile=/dev/null
logfile_maxbytes=0

[program:app]
stdout_logfile=/dev/fd/1
stdout_logfile_maxbytes=0
redirect_stderr=true
```
