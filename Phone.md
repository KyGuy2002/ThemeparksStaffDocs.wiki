# Phone
Lands, rides, shops, and other locations can be added to the phone.


## Editing A Location
You can add a location via config or an in game command.

### Via Config
Add the location to the corresponding file in McilPhone.  Pick an id, name, location, and other information.
Reload with `/reload-phone`

### Via In Game Command
Command: `/edit-phone <action> <id> <type> <status> <name> <description> <item> <model-data>`

`action`: Available: ADD, EDIT, DELETE  
**For Delete, you only need `action`, `id`, and `type`**  
`id`: What will be used in the /visit.  (ex: mk-castle)  
`type`: What page will it show up on.   Available: RIDES, PARKS, SHOPS, LOCATIONS  
`status`: who can access it.  Available: OPEN, DONORS, MAINTENANCE, CLOSED, SOON.  Staff can access anything, members can only access OPEN, donors can only access DONORS.  Please set it to what it will be when the park first opens, so stuff opening in phase 1 will be marked OPEN.  
`name`: Display name for the location.  `&`or`§`color codes are acceptable.  Use `_`underscore for spaces.  
`description`: Same as above, use `~`tilda for new line.  Make sure to start each line with `&f` for white, since by default minecraft makes it purple.  
`item`: Item to display in the gui.  
`model-data`: Custom model data to display in the gui.  Use 0 for none.  

**If its type`RIDES`, add args `coins` and `time-mins` to the end**  
`coins`: how many coins users will receive after riding.  
`time-mins`: about how long in minutes the ride is.  

Example: `/edit-phone add mk_trolley rides open &d&lMagic_Kingdom_Trolley Hop_on_the_Magic_Kingdom~Trolley_for_a_tour_of_the_park! minecart 5 10 2`  

The warp will be set to your current location, including head direction.  
Use `/visit <id>` to use the warp.