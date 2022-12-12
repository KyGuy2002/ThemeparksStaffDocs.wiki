# McilRides

This plugin handles all custom ride systems, as well as generic rides.

## For setting up generic rides
Generic rides currently include:
```
Train Carts Rides
```

### Config
Create a subdirectory in `rides` in the config folder named the ride id (max 15 characters).  
Copy the `config.yml` in `generic-ride-template` to a new subdirectory of  
`rides` and fill out the necessary fields.

### TCC Signs

#### Start A Ride
```
[+train]
ride
start
<ride-id>
```

#### Stop A Ride
```
[+train]
ride
stop
```

#### Ride Action (only for custom rides)
```
[+train]
ride
action
<action-name>
```

#### Dialog
```
[+train]
ride
dialog
<key>
```
Note this will use the dialog found in the config of whatever ride the player  
is currently in.

#### Picture
```
[+train]
ride
picture
<x y z>
```
The coordinates are where the flash with originate.  
Make sure the `x y z` are separated by 1 space.


## For creating custom rides (Plugin Modification)
Create the ride classes in a sub package of `rideTypes`.  
If the custom ride has a setup feature, add it to the `RideSetupManager`.  
If the ride has any initialization required, add that to the `McilRides` class under `// Initialize ride features`.