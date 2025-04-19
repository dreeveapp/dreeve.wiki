Keep track of your gear and stay on top of maintenance tasks with our **Gear Maintenance** feature. It allows you to:

- Automatically track gear usage based your Strava activities
- Monitor usage-based or time-based maintenance intervals.
- Visualize components and tasks with custom images.
- Organize everything via a simple YAML configuration.

---

## 🧠 How It Works

* Every time a Strava activity is synced, the system checks if the activity involves any of your tracked gear.
* It then calculates the usage of each attached component and updates the progress automatically.
* If the Strava activity title contains one of the configured hashtags, the app will reset the maintenance task and counters from the next activity onwards and will start re-tracking from 0 again.

https://github.com/user-attachments/assets/9be291ec-7de9-43be-b29f-e8da3c99d082

## 📦 Setup

* Make sure you referenced the directory where you want to manage your config as a volume

```yaml
services:
  app:
    image: robiningelbrecht/strava-statistics:latest
    volumes:
      - ./storage/gear-maintenance:/var/www/storage/gear-maintenance
```

* Create a new file `config.yml` in `./storage/gear-maintenance`
* Add the following to your YAML config:

```yaml
enabled: true
hashtagPrefix: 'sfs'
```

## 🔩 Components

Each component represents a part of your gear that you want to track maintenance for, such as a chain, cassette, or brake pads.

```yaml
- tag: 'chain'                 # Unique tag for the component
  label: 'Some cool chain'     # Friendly name for the UI
  imgSrc: 'chain.png'          # Optional image file in the same directory
  attachedTo:
    - 'g12337767'              # One or more Strava gear IDs
  maintenance:
    - tag: lubed               # Unique tag for the task
      label: Lube              # Friendly name
      interval:
        value: 500
        unit: km               # km, mi, hours, or days

```

Adding the tag `#sfs-chain-lubed` to your Strava activity title will reset the maintenance task and counters from the next activity onwards.
There's a complete example of a config file [in the repository](https://github.com/robiningelbrecht/statistics-for-strava/blob/master/gear-maintenance.example.yml). 

### Real life example

The following config is my own config used on https://statistics-for-strava.robiningelbrecht.be/gear-maintenance. You can use it as inspiration for you own:

```yml
enabled: true
hashtagPrefix: 'sfs'
components:
  - tag: 'shimano-cn-m8100'
    label: 'Shimano CN-M8100 XT & Ultegra 12 speed'
    imgSrc: 'component-shimano-cn-m8100.wepb'
    attachedTo:
      - 'bxxxxxx'
    maintenance:
      - tag: lubed
        label: Lube
        interval:
          value: 300
          unit: km
      - tag: replaced
        label: Replace
        interval:
          value: 900
          unit: km
  - tag: 'endurace-frame'
    label: 'Frame'
    imgSrc: 'component-canyon-frame.webp'
    attachedTo:
      - 'bxxxxxx'
    maintenance:
      - tag: coated
        label: Coat
        interval:
          value: 90
          unit: days
  - tag: 'shimano-ultrega-di2'
    label: 'Shimano Ultegra Di2'
    imgSrc: 'shimano-ultrega-di2.jpg'
    attachedTo:
      - 'bxxxxxx'
    maintenance:
      - tag: recharged
        label: Recharge
        interval:
          value: 2500
          unit: km
  - tag: 'zwift-ride-chain'
    label: 'Zwift Ride Chain'
    imgSrc: 'component-zwift-ride-chain.jpg'
    attachedTo:
      - 'bxxxxxx'
    maintenance:
      - tag: lubed
        label: Lube
        interval:
          value: 1000
          unit: km
gears:
  - gearId: 'bxxxxxx'
    imgSrc: 'gear-zwift-ride.jpeg'
  - gearId: 'bxxxxxx'
    imgSrc: 'canyon.webp'
```

## ⚙️ Gears

Define your Strava gear and associate images to display in the UI.

```yaml
gears:
  - gearId: 'g12337767'
    imgSrc: 'gear1.png'
```

Make sure the gearId matches your Strava gear, and the image is located in the same directory as this YAML config.

## ✅ Best Practices

* Keep tag values short and unique across all components and tasks.
* Be consistent with your hashtags
* Group components logically under relevant gear items.
* Choose intuitive labels and meaningful intervals to make maintenance easy.

## 🔍 How to Find Your Gear ID in Strava

To attach components to specific gear in your config, you’ll need the gear ID from Strava. Here’s how to find it:

* Go to [strava.com](https://www.strava.com/) and log in.
* Click your profile picture > Settings > My Gear.
* Click on the name of the gear (e.g. your bike).
* Look at the URL — the gear ID is the last part of it: https://www.strava.com/gear/g12345678

## 🚀 Coming Soon

* Automatic notifications when maintenance is due
* Detailed usage history per component
