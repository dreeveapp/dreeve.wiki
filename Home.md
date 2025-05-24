<p align="center">
  <img src="https://github.com/robiningelbrecht/statistics-for-strava/raw/master/public/assets/images/logo.svg" width="250" alt="Logo" >
</p>

<h1 align="center">Statistics for Strava</h1>

<p align="center">
<a href="https://github.com/robiningelbrecht/statistics-for-strava/actions/workflows/ci.yml"><img src="https://github.com/robiningelbrecht/statistics-for-strava/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="https://github.com/robiningelbrecht/statistics-for-strava/actions/workflows/docker-image.yml"><img src="https://github.com/robiningelbrecht/statistics-for-strava/actions/workflows/docker-image.yml/badge.svg" alt="Publish Docker image"></a>
<a href="https://raw.githubusercontent.com/robiningelbrecht/statistics-for-strava/refs/heads/master/LICENSE"><img src="https://img.shields.io/github/license/robiningelbrecht/statistics-for-strava?color=428f7e&logo=open%20source%20initiative&logoColor=white" alt="License"></a>
<a href="https://hub.docker.com/r/robiningelbrecht/strava-statistics"><img src="https://img.shields.io/docker/image-size/robiningelbrecht/strava-statistics" alt="Docker Image Size"></a>
<a href="https://hub.docker.com/r/robiningelbrecht/strava-statistics"><img src="https://img.shields.io/docker/pulls/robiningelbrecht/strava-statistics" alt="Docker pulls"></a>
<a href="https://hub.docker.com/r/robiningelbrecht/strava-statistics"><img src="https://img.shields.io/docker/v/robiningelbrecht/strava-statistics?sort=semver" alt="Docker version"></a>
<a href="https://discord.gg/p4zpZyCHNc"><img src="https://img.shields.io/badge/Statistics%20for%20Strava-%235865F4?logo=discord&logoColor=%23ffffff&label=%20&labelColor=585858" alt="Discord server"></a>  
</p>

---

* [Why does it take so long to import my data?](/robiningelbrecht/statistics-for-strava/wiki#why-does-it-take-so-long-to-import-my-data)
* [How does the `athlete weight history` in the `config.yaml` file work?](/robiningelbrecht/statistics-for-strava/wiki#how-does-the-athlete-weight-history-in-the-configyaml-file-work)
* [How does the `ftp history` in the `config.yaml` file work?](/robiningelbrecht/statistics-for-strava/wiki#how-does-the-ftp-history-in-the-configyaml-file-work)
* [A segment not tagged as a KOM in the segment filter?](/robiningelbrecht/statistics-for-strava/wiki#a-segment-not-tagged-as-a-kom-in-the-segment-filter)
* [Is dark mode supported?](/robiningelbrecht/statistics-for-strava/wiki#is-dark-mode-supported)

## Why does it take so long to import my data?

Running the import for the first time can take a while, depending on how many activities you have on Strava. Strava's API has a `rate limit` of `100 request per 15 minutes` and a `1000 requests per day`. We have to make sure this limit is not exceeded. See https://developers.strava.com/docs/rate-limits/. The app makes sure their is enough time between each request to not hit the 15 minute limit.

By default the app will only import `250 new activities per run` to avoid hitting rate limits. You can change this number in the `.env` file. If you still hit the daily rate limit, the app will automatically import the remaining activities the next day(s). 

## How does the `athlete weight history` in the `config.yaml` file work?

The `athlete weight history` is meant to represent a history or evolution of your body weight. It is needed to be able to calculate your relative power. Consider following example:

```yml
general:
  athlete:
    weight_history:
      "2024-11-21": 69.2
      "2023-04-03": 74.6
      "2023-01-01": 70.3
```

* For activities registered between `2023-01-01` and `2023-04-02` the weight `70.3` will be used
* For activities registered between `2023-04-03` and `2024-11-20` the weight `74.6` will be used
* For activities registered on or after `2024-11-21` the weight `69.2` will be used

> [!WARNING]
> After each change to these values, you need to run the `app:strava:import-data` command again

## How does the `ftp history` in the `config.yaml` file work?

The `ftp history` is meant to represent a history or evolution of your FTP. It is needed to be able to calculate activity intensity. Consider following example:

```yml
general:
  athlete:
    ftp_history:
      "2024-11-21": 243
      "2023-04-03": 209
      "2023-01-01": 200
```

* For activities registered between `2023-01-01` and `2023-04-02` the FTP value `200` will be used
* For activities registered between `2023-04-03` and `2024-11-20` the FTP value `209` will be used
* For activities registered on or after `2024-11-21` the FTP value `243` will be used

If you do not know what FTP is or you don't need it, leave this value empty:

```yml
general:
  athlete:
    ftp_history: []
```

> [!WARNING]
> After each change to these values, you need to run the `app:strava:import-data` command again

## A segment not tagged as a KOM in the segment filter?

[Open a new issue](https://github.com/robiningelbrecht/statistics-for-strava/issues/new?assignees=robiningelbrecht&labels=improvement&projects=&template=report-missing-kom-segment.md&title=) and reference the Strava segment

## Is dark mode supported?

No, dark mode is not supported (anymore). There were too much issues rendering the charts properly in dark mode. If you really want to use the app in dark mode, I advise you to install [Dark Reader](https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh)