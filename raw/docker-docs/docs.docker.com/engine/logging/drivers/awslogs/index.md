---
{"title": "Amazon CloudWatch Logs logging driver", "url": "https://docs.docker.com/engine/logging/drivers/awslogs/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# First event
[May 01, 2017 19:00:01] A message was logged

# Second event
[May 01, 2017 19:00:04] Another multi-line message was logged
Some random message
with some random words

# Third event
[May 01, 2017 19:01:32] Another message was logged
```

The following `strftime` codes are supported:

  Code   Meaning                                                            Example
  ------ ------------------------------------------------------------------ ----------
  `%a`   Weekday abbreviated name.                                          Mon
  `%A`   Weekday full name.                                                 Monday
  `%w`   Weekday as a decimal number where 0 is Sunday and 6 is Saturday.   0
  `%d`   Day of the month as a zero-padded decimal number.                  08
  `%b`   Month abbreviated name.                                            Feb
  `%B`   Month full name.                                                   February
  `%m`   Month as a zero-padded decimal number.                             02
  `%Y`   Year with century as a decimal number.                             2008
  `%y`   Year without century as a zero-padded decimal number.              08
  `%H`   Hour (24-hour clock) as a zero-padded decimal number.              19
  `%I`   Hour (12-hour clock) as a zero-padded decimal number.              07
  `%p`   AM or PM.                                                          AM
  `%M`   Minute as a zero-padded decimal number.                            57
  `%S`   Second as a zero-padded decimal number.                            04
  `%f`   Microseconds as a zero-padded decimal number.                      000345
  `%z`   UTC offset in the form +HHMM or -HHMM.                             +1300
  `%Z`   Time zone name.                                                    PST
  `%j`   Day of the year as a zero-padded decimal number.                   363

In addition, the following non-`strftime` codes are supported:

  Code   Meaning                                                                Example
  ------ ---------------------------------------------------------------------- ---------
  `%L`   Milliseconds as a zero-padded decimal number preceded with a period.   .123

### [awslogs-multiline-pattern](#awslogs-multiline-pattern) {#awslogs-multiline-pattern .flex .items-center .gap-2}

The `awslogs-multiline-pattern` option defines a multi-line start pattern using a regular expression. A log message consists of a line that matches the pattern and any following lines that don\'t match the pattern. Thus the matched line is the delimiter between log messages.

This option is ignored if `awslogs-datetime-format` is also configured.

> Note
>
> Multi-line logging performs regular expression parsing and matching of all log messages. This may have a negative impact on logging performance.

Consider the following log stream, where each log message should start with the pattern `INFO`:

``` {.chroma tabindex="0"}
INFO A message was logged
INFO Another multi-line message was logged
     Some random message
INFO Another message was logged
```

You can use the regular expression of `^INFO`:

``` {.chroma tabindex="0"}
$ docker run \
    --log-driver=awslogs \
    --log-opt awslogs-region=us-east-1 \
    --log-opt awslogs-group=myLogGroup \
    --log-opt awslogs-multiline-pattern='^INFO' \
    ...
```

This parses the logs into the following CloudWatch log events:

``` {.chroma tabindex="0"}
# First event
INFO A message was logged

# Second event
INFO Another multi-line message was logged
     Some random message

# Third event
INFO Another message was logged
```

### [tag](#tag) {#tag .flex .items-center .gap-2}

Specify `tag` as an alternative to the `awslogs-stream` option. `tag` interprets Go template markup, such as `{{.ID}}`, `{{.FullID}}` or `{{.Name}}` `docker.{{.ID}}`. See the [tag option documentation](https://docs.docker.com/engine/logging/log_tags/) for details on supported template substitutions.

When both `awslogs-stream` and `tag` are specified, the value supplied for `awslogs-stream` overrides the template specified with `tag`.

If not specified, the container ID is used as the log stream.

> Note
>
> The CloudWatch log API doesn\'t support `:` in the log name. This can cause some issues when using the `{{ .ImageName }}` as a tag, since a Docker image has a format of `IMAGE:TAG`, such as `alpine:latest`. Template markup can be used to get the proper format. To get the image name and the first 12 characters of the container ID, you can use:
>
> ``` {.chroma tabindex="0"}
> --log-opt tag='{{ with split .ImageName ":" }}{{join . "_"}}{{end}}-{{.ID}}'
> ```
>
> the output is something like: `alpine_latest-bf0072049c76`

### [awslogs-force-flush-interval-seconds](#awslogs-force-flush-interval-seconds) {#awslogs-force-flush-interval-seconds .flex .items-center .gap-2}

The `awslogs` driver periodically flushes logs to CloudWatch.

The `awslogs-force-flush-interval-seconds` option changes log flush interval seconds.

Default is 5 seconds.

### [awslogs-max-buffered-events](#awslogs-max-buffered-events) {#awslogs-max-buffered-events .flex .items-center .gap-2}

The `awslogs` driver buffers logs.

The `awslogs-max-buffered-events` option changes log buffer size.

Default is 4K.

## [Credentials](#credentials) {#credentials .flex .items-center .gap-2}

You must provide AWS credentials to the Docker daemon to use the `awslogs` logging driver. You can provide these credentials with the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` environment variables, the default AWS shared credentials file (`~/.aws/credentials` of the root user), or if you are running the Docker daemon on an Amazon EC2 instance, the Amazon EC2 instance profile.

> Note
>
> Docker reads AWS credentials when the container starts. If you use a shared AWS credentials file with temporary credentials, updating the file later does not automatically update the credentials used by the running container. When the temporary credentials expire, log delivery to Amazon CloudWatch Logs can fail. Restart the container after refreshing the credentials so Docker can load the updated values.

Credentials must have a policy applied that allows the `logs:CreateLogStream` and `logs:PutLogEvents` actions, as shown in the following example.

``` {.chroma tabindex="0"}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Effect": "Allow",
      "Resource": "*"
    }
  ]
}
```
