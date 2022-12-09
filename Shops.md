# Shops

Shops consist of an npc with a gui and items on the shelves.


## Creating The Shop
Currently, the shop must be created in config.  Please contact an owner, or use `/add-task` in discord and select `Themeparks > Add Ride/Shop To Phone`.

<details>
  <summary>**For Owners**</summary>
  Add a shop to the config of McbbThemeparksShops.  Pick an id, name, and list all the items by their ids.
  Reload with `/reload-shops`
</details>


## Creating Items
New items must also be created in config.  Please contact an owner, or use `/add-task` in discord and select `Themeparks > Add Ride/Shop To Phone`.

<details>
  <summary>**For Owners**</summary>
  Add a item to the config of McbbThemeparksShops.  Use a numerical id, add a name, description, item, model data, and price.
  Reload with `/reload-shops`
</details>


## Adding Items To Shop
Items must be added to a shop in config.  Please contact an owner, or use `/add-task` in discord and select `Themeparks > Add Ride/Shop To Phone`.

<details>
  <summary>**For Owners**</summary>
  Add the item id to the list of items in the shop to the config of McbbThemeparksShops.
  Reload with `/reload-shops`
</details>


## Making A Citizens NPC Show The GUI
Execute the command `/npc command add -r -l openshop <p> %id%` with the npc selected.  Replace `%id%` with the alphanumerical id of the shop.


## Put Items On A Shelf
Use ArmorStandTools to position the item.  Put the item (bought from any shop gui) on the head of the armor stand.  Set the armor stand to invisible, but **not** invulnerable.  Now use `/setshoptrigger %id%` while pointing at the armor stand wearing the item.  Replace `%id%` with the numerical id of the item.  This can be found in the item's lore.  **Don't interact with the item while in bypass!  Use `/rg bypass` to disable!**


## Remove The Purchase Prompt From A Shelf Item
Use `/setshoptrigger remove` while pointing at the armor stand wearing the item.  Make sure to set it back up once your done!