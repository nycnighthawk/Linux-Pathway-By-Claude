---
{"title": "Running containers", "url": "https://docs.docker.com/engine/containers/run/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# sshfs sven@10.10.10.20:/home/sven /mnt
The authenticity of host '10.10.10.20 (10.10.10.20)' can't be established.
ECDSA key fingerprint is 25:34:85:75:25:b0:17:46:05:19:04:93:b5:dd:5f:c6.
Are you sure you want to continue connecting (yes/no)? yes
sven@10.10.10.20's password:

root@30aa0cfaf1b5:/# ls -la /mnt/src/docker

total 1516
drwxrwxr-x 1 1000 1000   4096 Dec  4 06:08 .
drwxrwxr-x 1 1000 1000   4096 Dec  4 11:46 ..
-rw-rw-r-- 1 1000 1000     16 Oct  8 00:09 .dockerignore
-rwxrwxr-x 1 1000 1000    464 Oct  8 00:09 .drone.yml
drwxrwxr-x 1 1000 1000   4096 Dec  4 06:11 .git
-rw-rw-r-- 1 1000 1000    461 Dec  4 06:08 .gitignore
....
```

The default seccomp profile will adjust to the selected capabilities, in order to allow use of facilities allowed by the capabilities, so you should not have to adjust this.

## [Overriding image defaults](#overriding-image-defaults) {#overriding-image-defaults .flex .items-center .gap-2}

When you build an image from a [Dockerfile](https://docs.docker.com/reference/dockerfile/) , or when committing it, you can set a number of default parameters that take effect when the image starts up as a container. When you run an image, you can override those defaults using flags for the `docker run` command.

-   [Default entrypoint](#default-entrypoint)
-   [Default command and options](#default-command-and-options)
-   [Expose ports](#exposed-ports)
-   [Environment variables](#environment-variables)
-   [Healthcheck](#healthchecks)
-   [User](#user)
-   [Working directory](#working-directory)

### [Default command and options](#default-command-and-options) {#default-command-and-options .flex .items-center .gap-2}

The command syntax for `docker run` supports optionally specifying commands and arguments to the container\'s entrypoint, represented as `[COMMAND]` and `[ARG...]` in the following synopsis example:

``` {.chroma tabindex="0"}
$ docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
```

This command is optional because whoever created the `IMAGE` may have already provided a default `COMMAND`, using the Dockerfile `CMD` instruction. When you run a container, you can override that `CMD` instruction just by specifying a new `COMMAND`.

If the image also specifies an `ENTRYPOINT` then the `CMD` or `COMMAND` get appended as arguments to the `ENTRYPOINT`.

### [Default entrypoint](#default-entrypoint) {#default-entrypoint .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
--entrypoint="": Overwrite the default entrypoint set by the image
```

The entrypoint refers to the default executable that\'s invoked when you run a container. A container\'s entrypoint is defined using the Dockerfile `ENTRYPOINT` instruction. It\'s similar to specifying a default command because it specifies, but the difference is that you need to pass an explicit flag to override the entrypoint, whereas you can override default commands with positional arguments. The defines a container\'s default behavior, with the idea that when you set an entrypoint you can run the container *as if it were that binary*, complete with default options, and you can pass in more options as commands. But there are cases where you may want to run something else inside the container. This is when overriding the default entrypoint at runtime comes in handy, using the `--entrypoint` flag for the `docker run` command.

The `--entrypoint` flag expects a string value, representing the name or path of the binary that you want to invoke when the container starts. The following example shows you how to run a Bash shell in a container that has been set up to automatically run some other binary (like `/usr/bin/redis-server`):

``` {.chroma tabindex="0"}
$ docker run -it --entrypoint /bin/bash example/redis
```

The following examples show how to pass additional parameters to the custom entrypoint, using the positional command arguments:

``` {.chroma tabindex="0"}
$ docker run -it --entrypoint /bin/bash example/redis -c ls -l
$ docker run -it --entrypoint /usr/bin/redis-cli example/redis --help
```

You can reset a containers entrypoint by passing an empty string, for example:

``` {.chroma tabindex="0"}
$ docker run -it --entrypoint="" mysql bash
```

> Note
>
> Passing `--entrypoint` clears out any default command set on the image. That is, any `CMD` instruction in the Dockerfile used to build it.

### [Exposed ports](#exposed-ports) {#exposed-ports .flex .items-center .gap-2}

By default, when you run a container, none of the container\'s ports are exposed to the host. This means you won\'t be able to access any ports that the container might be listening on. To make a container\'s ports accessible from the host, you need to publish the ports.

You can start the container with the `-P` or `-p` flags to expose its ports:

-   The `-P` (or `--publish-all`) flag publishes all the exposed ports to the host. Docker binds each exposed port to a random port on the host.

    The `-P` flag only publishes port numbers that are explicitly flagged as exposed, either using the Dockerfile `EXPOSE` instruction or the `--expose` flag for the `docker run` command.

-   The `-p` (or `--publish`) flag lets you explicitly map a single port or range of ports in the container to the host.

The port number inside the container (where the service listens) doesn\'t need to match the port number published on the outside of the container (where clients connect). For example, inside the container an HTTP service might be listening on port 80. At runtime, the port might be bound to 42800 on the host. To find the mapping between the host ports and the exposed ports, use the `docker port` command.

### [Environment variables](#environment-variables) {#environment-variables .flex .items-center .gap-2}

Docker automatically sets some environment variables when creating a Linux container. Docker doesn\'t set any environment variables when creating a Windows container.

The following environment variables are set for Linux containers:

  Variable     Value
  ------------ ------------------------------------------------------------------------------------------------------
  `HOME`       Set based on the value of `USER`
  `HOSTNAME`   The hostname associated with the container
  `PATH`       Includes popular directories, such as `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
  `TERM`       `xterm` if the container is allocated a pseudo-TTY

Additionally, you can set any environment variable in the container by using one or more `-e` flags. You can even override the variables mentioned above, or variables defined using a Dockerfile `ENV` instruction when building the image.

If you name an environment variable without specifying a value, the current value of the named variable on the host is propagated into the container\'s environment:

``` {.chroma tabindex="0"}
$ export today=Wednesday
$ docker run -e "deep=purple" -e today --rm alpine env

PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=d2219b854598
deep=purple
today=Wednesday
HOME=/root
```

``` {.chroma tabindex="0"}
PS C:\> docker run --rm -e "foo=bar" microsoft/nanoserver cmd /s /c set
ALLUSERSPROFILE=C:\ProgramData
APPDATA=C:\Users\ContainerAdministrator\AppData\Roaming
CommonProgramFiles=C:\Program Files\Common Files
CommonProgramFiles(x86)=C:\Program Files (x86)\Common Files
CommonProgramW6432=C:\Program Files\Common Files
COMPUTERNAME=C2FAEFCC8253
ComSpec=C:\Windows\system32\cmd.exe
foo=bar
LOCALAPPDATA=C:\Users\ContainerAdministrator\AppData\Local
NUMBER_OF_PROCESSORS=8
OS=Windows_NT
Path=C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Users\ContainerAdministrator\AppData\Local\Microsoft\WindowsApps
PATHEXT=.COM;.EXE;.BAT;.CMD
PROCESSOR_ARCHITECTURE=AMD64
PROCESSOR_IDENTIFIER=Intel64 Family 6 Model 62 Stepping 4, GenuineIntel
PROCESSOR_LEVEL=6
PROCESSOR_REVISION=3e04
ProgramData=C:\ProgramData
ProgramFiles=C:\Program Files
ProgramFiles(x86)=C:\Program Files (x86)
ProgramW6432=C:\Program Files
PROMPT=$P$G
PUBLIC=C:\Users\Public
SystemDrive=C:
SystemRoot=C:\Windows
TEMP=C:\Users\ContainerAdministrator\AppData\Local\Temp
TMP=C:\Users\ContainerAdministrator\AppData\Local\Temp
USERDOMAIN=User Manager
USERNAME=ContainerAdministrator
USERPROFILE=C:\Users\ContainerAdministrator
windir=C:\Windows
```

### [Healthchecks](#healthchecks) {#healthchecks .flex .items-center .gap-2}

The following flags for the `docker run` command let you control the parameters for container healthchecks:

  Option                      Description
  --------------------------- ---------------------------------------------------------------------------------------
  `--health-cmd`              Command to run to check health
  `--health-interval`         Time between running the check
  `--health-retries`          Consecutive failures needed to report unhealthy
  `--health-timeout`          Maximum time to allow one check to run
  `--health-start-period`     Start period for the container to initialize before starting health-retries countdown
  `--health-start-interval`   Time between running the check during the start period
  `--no-healthcheck`          Disable any container-specified `HEALTHCHECK`

Example:

``` {.chroma tabindex="0"}
$ docker run --name=test -d \
    --health-cmd='stat /etc/passwd || exit 1' \
    --health-interval=2s \
    busybox sleep 1d
$ sleep 2; docker inspect --format='{{.State.Health.Status}}' test
healthy
$ docker exec test rm /etc/passwd
$ sleep 2; docker inspect --format='{{json .State.Health}}' test
{
  "Status": "unhealthy",
  "FailingStreak": 3,
  "Log": [
    {
      "Start": "2016-05-25T17:22:04.635478668Z",
      "End": "2016-05-25T17:22:04.7272552Z",
      "ExitCode": 0,
      "Output": "  File: /etc/passwd\n  Size: 334       \tBlocks: 8          IO Block: 4096   regular file\nDevice: 32h/50d\tInode: 12          Links: 1\nAccess: (0664/-rw-rw-r--)  Uid: (    0/    root)   Gid: (    0/    root)\nAccess: 2015-12-05 22:05:32.000000000\nModify: 2015..."
    },
    {
      "Start": "2016-05-25T17:22:06.732900633Z",
      "End": "2016-05-25T17:22:06.822168935Z",
      "ExitCode": 0,
      "Output": "  File: /etc/passwd\n  Size: 334       \tBlocks: 8          IO Block: 4096   regular file\nDevice: 32h/50d\tInode: 12          Links: 1\nAccess: (0664/-rw-rw-r--)  Uid: (    0/    root)   Gid: (    0/    root)\nAccess: 2015-12-05 22:05:32.000000000\nModify: 2015..."
    },
    {
      "Start": "2016-05-25T17:22:08.823956535Z",
      "End": "2016-05-25T17:22:08.897359124Z",
      "ExitCode": 1,
      "Output": "stat: can't stat '/etc/passwd': No such file or directory\n"
    },
    {
      "Start": "2016-05-25T17:22:10.898802931Z",
      "End": "2016-05-25T17:22:10.969631866Z",
      "ExitCode": 1,
      "Output": "stat: can't stat '/etc/passwd': No such file or directory\n"
    },
    {
      "Start": "2016-05-25T17:22:12.971033523Z",
      "End": "2016-05-25T17:22:13.082015516Z",
      "ExitCode": 1,
      "Output": "stat: can't stat '/etc/passwd': No such file or directory\n"
    }
  ]
}
```

The health status is also displayed in the `docker ps` output.

### [User](#user) {#user .flex .items-center .gap-2}

The default user within a container is `root` (uid = 0). You can set a default user to run the first process with the Dockerfile `USER` instruction. When starting a container, you can override the `USER` instruction by passing the `-u` option.

``` {.chroma tabindex="0"}
-u="", --user="": Sets the username or UID used and optionally the groupname or GID for the specified command.
```

The following examples are all valid:

``` {.chroma tabindex="0"}
--user=[ user | user:group | uid | uid:gid | user:gid | uid:group ]
```

> Note
>
> If you pass a numeric user ID, it must be in the range of 0-2147483647. If you pass a username, the user must exist in the container.

### [Working directory](#working-directory) {#working-directory .flex .items-center .gap-2}

The default working directory for running binaries within a container is the root directory (`/`). The default working directory of an image is set using the Dockerfile `WORKDIR` command. You can override the default working directory for an image using the `-w` (or `--workdir`) flag for the `docker run` command:

``` {.chroma tabindex="0"}
$ docker run --rm -w /my/workdir alpine pwd
/my/workdir
```

If the directory doesn\'t already exist in the container, it\'s created.
