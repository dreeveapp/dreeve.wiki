## What does the error `SQLSTATE[HY000] [14] unable to open database file` mean and how can I fix it?

If you encounter this error, it means the container does not have permissions to write to the hot system. There's an https://github.com/robiningelbrecht/strava-statistics/issues/57 to investigate this. In the mean time, you can run following commands to fix this manually:

```bash
> chmod -R 777 storage/database
> chmod -R 777 storage/files
```

## How do the `ATHLETE_WEIGHTS` in the .env file work?

The `ATHLETE_WEIGHTS` are meant to represent a history or evolution of your body weight. They are needed to be able to calculate your relative power. Consider following example:

```bash
ATHLETE_WEIGHTS='{
    "2024-11-21": 69.2,
    "2023-04-03": 74.6,
    "2023-01-01": 70.3
}'
```

* For activities registered between `2023-01-01` and `2023-04-02` the weight `70.3` will be used
* For activities registered between `2023-04-03` and `2024-11-20` the weight `74.6` will be used
* For activities registered on or after `2024-11-21` the weight `69.2` will be used

## How do the `FTP_VALUES` in the .env file work?

The `FTP_VALUES` are meant to represent a history or evolution of your FTP. They are needed to be able to calculate activity intensity. Consider following example:

```bash
FTP_VALUES='{
    "2024-11-21": 243,
    "2023-04-03": 209,
    "2023-01-01": 200
}'
```

* For activities registered between `2023-01-01` and `2023-04-02` the FTP value `200` will be used
* For activities registered between `2023-04-03` and `2024-11-20` the FTP value `209` will be used
* For activities registered on or after `2024-11-21` the FTP value `243` will be used

## What does the error `Invalid FTP_VALUES detected in .env file. Make sure the string is valid JSON` mean?

This means the `FTP_VALUES` in your .env file is not valid JSON. Use a [JSON validator](https://jsonformatter.org/) to validate your JSON