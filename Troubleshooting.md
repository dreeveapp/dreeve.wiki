## Crontab jobs are not running

### Verify crontab is correctly copied

Exec into the container and run
```shell
ls -la /config/crontabs
```

Your output should look like this

```shell
total 12
drwxr-xr-x 2 nobody abc 4096 Jun  3 10:26 .
drwxr-xr-x 1 nobody abc 4096 Jun  3 10:26 ..
-rw-r--r-- 1 nobody abc 1185 Jun  3 10:26 abc
```

Importantly, `abc` should be present and owned by `nobody:abc` with at least `read` permissions.

If it not present or has incorrect permissions/ownership then make sure portainer is not override the files with a mount/volume somehow.

### Verify cron is running

Exec into the container and run
```shell
ps aux
```
In this list you should see two processes that look like this:

```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root          36  0.0  0.0    220    72 ?        S    10:26   0:00 s6-supervise svc-cron
...
root         160  0.0  0.0   1628   972 ?        Ss   10:26   0:00 busybox crond -f -S -l 5
```

If it's not running it might be that portainer has overridden the entrypoint or command for the container. Verify it is **not** overridden and is using the default/empty entrypoint and command.