# Shops

Shops consist of an npc with a gui and items on the shelves.


## Creating A Shop
You can create a shop via config or an in game command.

### Via Config
Add a shop to the config of McbbThemeparksShops.  Pick an id, name, and list all the items by their ids.
Reload with `/reload-shops`

### Via In Game Commands
Command: `/edit-shops ADD <id> <name> <items>`  

`id`: What will be used to open the gui.  (ex: mk-castle)  
`name`: Display name for the shop.  `&`or`§`color codes are acceptable.  Use `_`underscore for spaces.
`items`: Comma (no space) separated list of item ids to include in the shop.  (ex: 1,2,3)

Example: `/edit-shops ADD mk_trolley &d&lMagic_Kingdom_Emporium 1,2,3,7`


## Creating Items
You can create a shop item via config or an in game command.

### Via Config
Add a item to the config of McbbThemeparksShops.  Use a numerical id, add a name, description, item, model data, and price.
Reload with `/reload-shops`  

### Via In Game Commands
Command: `/edit-shop-items ADD <id> <name> <description> <item> <model-data> <price>`

`id`: NUMERIC id of the item, for use in shelf items and guis.  Use `?` for auto.  
`name`: Display name for the item.  `&`or`§`color codes are acceptable.  Use `_`underscore for spaces.  
`description`: Same as above, use `~`tilda for new line.  Make sure to start each line with `&f` for white, since by default minecraft makes it purple.  
`item`: Item to display in the gui and give customers.  
`model-data`: Custom model data to display in the gui and give customers.  Use 0 for none.  
`price`: How many coins this item costs.  

Example: `/edit-shop-items ADD ? &c&lMickey_Ears &f&lWear_this_heat~&f&lto_become_mickey! iron_ingot 12 6`


## Adding Items To A Shop
You can add items to a shop via config or an in game command.

### Via Config
Add the item id to the list of items in the shop to the config of McbbThemeparksShops.
Reload with `/reload-shops`

### Via In Game Commands
Command: `/edit-shops ADD-ITEMS <id> <items>`

`id`: ID of the shop.  
`items`: Comma (no space) separated list of item ids to include in the shop.  (ex: 1,2,3)

Example: `/edit-shops ADD-ITEMS mk_trolley 1,2,3,7`

**REMOVE ITEMS WITH `REMOVE-ITEMS` INSTEAD OF `ADD-ITEMS`**


## Adding Global Shop Items
Global items show up in every shop.  You can add them in config or via in game commands.

### Via Config
Add the item id to the list of items in the `global` section to the config of McilShops.
Reload with `/reload-shops`

### Via In Game Commands
Command: `/edit-shops GLOBAL-SET <items>`

`items`: Comma (no space) separated list of item ids to include in the shop.  (ex: 1,2,3)

Example: `/edit-shops GLOBAL-SET 1,2,3,7`

**THIS WILL OVERWRITE ANY EXISTING GLOBAL ITEMS**


## Delete A Shop
You can delete an entire shop in config or via in game commands.  This will not delete the items in that shop.

### Via Config
Delete the shop (by id) in the `shops` section of the McilShops config file.

### Via In Game Commands
Command: `/edit-shops DELETE <id>`

`id`: ID of the shop.  

Example: `/edit-shops DELETE mk-emporium`


## Delete An Item
You can delete a specific item via config or in game commands.

### Via Config
Delete the item (by id) in the `items` section of the McilShops config file.  
Then delete every occurrence of that item id in all shops in the `shops` section.  

### Via In Game Commands
Command: `/edit-shop-items DELETE <id>`

`id`: The NUMERIC id of the shop item.

Example: `/edit-shops DELETE 6`


## Making A Citizens NPC Show The GUI
Execute the command `/npc command add -r -l openshop <p> %id%` with the npc selected.  Replace `%id%` with the alphanumerical id of the shop.


## Put Items On A Shelf
Use ArmorStandTools to position the item.  Put the item (bought from any shop gui) on the head of the armor stand.  Set the armor stand to invisible, but **not** invulnerable.  Now use `/setshoptrigger %id%` while pointing at the armor stand wearing the item.  Replace `%id%` with the numerical id of the item.  This can be found in the item's lore.  **Don't interact with the item while in bypass!  Use `/rg bypass` to disable!**


## Remove The Purchase Prompt From A Shelf Item
Use `/setshoptrigger remove` while pointing at the armor stand wearing the item.  Make sure to set it back up once your done!