## Using crontab

You can configure a crontab on your host system:

```bash
0 18 * * * docker compose exec app bin/console app:strava:import-data && 
docker compose exec app bin/console app:strava:build-files
```

## Using an Ofelia Docker container

> [Ofelia](https://github.com/mcuadros/ofelia) is a modern and low footprint job scheduler for docker environments, built on Go. Ofelia aims to be a replacement for the old fashioned cron.

An example of a `docker-compose.yml` file:

```yml
services:
  scheduler:
    image: mcuadros/ofelia:latest
    restart: "unless-stopped"
    depends_on:
      - app
    command: daemon --docker
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /srv/storage/strava/ofelia:/ofelia:rw
    labels:
      ofelia.save-folder: /ofelia
  app:
    image: robiningelbrecht/strava-statistics:latest
    env_file: ./.env
    volumes:
      - /srv/storage/strava/build:/var/www/build:rw
      - /srv/storage/strava/database:/var/www/storage/database:rw
      - /srv/storage/strava/files:/var/www/storage/files:rw
      - ./refresh.sh:/bin/refresh.sh
    ports:
      - 8180:8080
    labels:
      ofelia.enabled: "true"
      ofelia.job-exec.import.schedule: "0 0 2 * * *"
      ofelia.job-exec.import.command: "sh bin/console app:strava:import-data && bin/console app:strava:build-files"
```

Thanks to @pdoteter for investigating this!