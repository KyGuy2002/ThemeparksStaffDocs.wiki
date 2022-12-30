# Ride Boarding
A ride boarding system can be setup easily!  
**NOTE:** Make sure to create a ride file for the ride this station is for!  


## How it works
Each ride has a `Station`.  A station can contain multiple, or just 1, `Zone`.  Each zone contains 1 or more `Tracks`.  

You can define a Worldguard region with any name, and set the custom flag property `ride-boarding` to the ID of the ride this is for.  If theres multiple zones in this station, you will set the flag to `ride-id|station-id`.  It should look like this: `mk-buzz`, or `mk-space-m|left`.  

Trains are spawned via a redstone torch placed down next to a TrainCarts spawner sign.  Each `Track` will have one of these.  


## Ride Spawning Types
There are 3 types of ride spawning:  
`EVERY`      Spawn a car on every track                       - Zone/Station Wide Cooldown  
`ALTERNATE`  Spawn a car on 1 track, alternating every time   - Zone/Station Wide Cooldown  
`AVAILABLE`  Spawn a car on any available track               - Per Track Cooldown  
**NOTE:** Mode `ALTERNATE` will impose a cooldown even if there's another available track in the zone.  Mode `AVAILABLE` is perfered, as a cooldown will only be present if no tracks are open.  


## Station Wide Cooldown
The config option `station-wide-cooldown` determins how cooldowns will work.  
When using modes `EVERY` or `ALTERNATE`, should the cooldown be specific per zone, or the same for the entire station?  
If this is enabled, it will cause players to wait a cooldown even if one of the zones is empty.  
**NOTE:** Mode `AVAILABLE` always uses a per track cooldown, so this option has no effect.  


# Examples
These are just some examples, but they can be expanded to use as many zones or tracks as you need!


## Simple Ride
A simple ride will just have 1 track, so you will only create 1 zone inside the station.  This will work for the majority of rides.  
```
boarding:
  spawn: EVERY
  station-wide-cooldown: true

  cooldown: 30

  ready-actionbar: "§fYour Car Is §a§lReady"
  cooldown-actionbar: "§fBoarding In §a§l{seconds}"

  zones:
    main:
      1:
        x: -108
        y: 87
        z: 148
```


## Dual Zone Ride (Like Magic Kingdoms's Space Mountain)
Some rides have 2 tracks, but each one has their own queue and cooldown.  
```
boarding:
  spawn: EVERY
  station-wide-cooldown: false

  cooldown: 30

  ready-actionbar: "§fYour Car Is §a§lReady"
  cooldown-actionbar: "§fBoarding In §a§l{seconds}"

  zones:
    left:
      1:
        x: -108
        y: 87
        z: 148
    right:
      1:
        x: -345
        y: 87
        z: 187
```


## Dual Track, Both Spawn At Same Time
Some rides have 2 tracks, and both should spawn the car at the same time.  
```
boarding:
  spawn: EVERY
  station-wide-cooldown: true

  cooldown: 30

  ready-actionbar: "§fYour Car Is §a§lReady"
  cooldown-actionbar: "§fBoarding In §a§l{seconds}"

  zones:
    main:
      1:
        x: -108
        y: 87
        z: 148
      1:
        x: -345
        y: 87
        z: 187
```


## Dual Track, Alternate Spawning
If we modify the previous example, this time instead of the car spawning on both sides, it will alternate, and each time it will spawn on an opposite side.  
```
boarding:
  spawn: ALTERNATE
  station-wide-cooldown: true

  cooldown: 30

  ready-actionbar: "§fYour Car Is §a§lReady"
  cooldown-actionbar: "§fBoarding In §a§l{seconds}"

  zones:
    main:
      1:
        x: -108
        y: 87
        z: 148
      1:
        x: -345
        y: 87
        z: 187
```


## Dual Track, Both Operate Independantly
This configuration is simmiler to the previous, but instead of alternating, it will automatically pick the least used track, or whatever one has the shortest cooldown.  Smart!  
```
boarding:
  spawn: AVAILABLE
  station-wide-cooldown: false # <- This option is ignored in this example because were using mode AVAILABLE

  cooldown: 30

  ready-actionbar: "§fYour Car Is §a§lReady"
  cooldown-actionbar: "§fBoarding In §a§l{seconds}"

  zones:
    main:
      1:
        x: -108
        y: 87
        z: 148
      1:
        x: -345
        y: 87
        z: 187
```