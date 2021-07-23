This page will explain every detail about default config.yml provided by cosmin
this file is found under /plugins/Cosmin/config.yml

### Messages

*Pro Tip*: use "" to display no message when specific event is triggered

```yaml
messages:
  no-permission: "&7[Cosmin] &eYou dont have permission to run the command"
  cant-deequip: "&7[Cosmin] &eThe armor is forced equiped cant remove it"
```

`no-permission`: sent when player dosnt have permission to run a specific command
`cant-deequip`: sent when player tries to deequip forced armor from [`/cosmin equip`](./Commands#cosmin-equip) command

### Aliases

list of command aliases for [`/cosmetics`](./Commands#cosmetics) to open the main cosmetic gui, default values are
might need to reload or restart server for changes to take effect
```yaml
aliases: [cosmetics,cos]
``` 

### Inventory Titles

the titles of various inventories shown to player
these titles support [PlaceHolder-API](https://www.spigotmc.org/resources/placeholderapi.6245/) too
%page% is only for those inventory titles which contain pages
```yaml
inventory-titles:
  main-gui: "Cosmetic Gui"
  helmet-page: "Helmet: %page%"
  chestplate-page: "Chestplate: %page%"
  leggings-page: "Leggings: %page%"
  boots-page: "Boots: %page%"
  offhand-page: "OffHand: %page%"
  cosmetic-sets-page: "Cosmetic Sets: %page%"
```

### Database

this section of config lets you handle the MySQL database
database will ONLY sync player's cosmin inventory and not the items you create in items folder
if database is enabled 

```yaml
database:
  enabled: false
  host: address
  port: port
  username: ""
  password: ""
  name: "name of data base"
```

### Allow External Armor

this section allows to toggle weather or not players should able to
place there own armor pieces in the fake armor slots

```yaml
allow-external-armor:
  HEAD: true
  CHEST: true
  LEGS: true
  FEET: true
  OFFHAND: true
```

### Allow empty slots

weather or not to allow use of empty slot(AIR) to hide the armor completely

```yaml
allow-empty-slots:
  HEAD: true
  CHEST: true
  LEGS: true
  FEET: true
  OFFHAND: true
```

### Wardrobe Enabled

weather or not wardrobe is enabled for the specified slot

```yaml
wardrobe-enabled:
  HEAD: true
  CHEST: true
  LEGS: true
  FEET: true
  OFFHAND: true 
```

### Inventory Hotkeys

this section allows you to assign clicktypes to change certain things in Cosmetic Inventory<br>
`toggle-display` = on clicked it will toggle the display of armor present in respective fake equipment slot<br>
`open-wardrobe` = on clicked it will open the wardrobe inventory page for respective fake equipment slot<br>
`clear-wardrobe-item` = on clicked it will remove the item in respective slot only if its wardrobe item<br>
`open-cosmetic-set-gui` = on clicked(item present in slot 0) it will open cosmetic set gui<br>
`clear-cosmetic-set` = on clicked it will clear the entire fake armor set player is wearing 

```yaml
hot-keys:
  toggle-display: LEFT
  open-wardrobe: RIGHT
  clear-wardrobe-item: DROP
  open-cosmetic-set-gui: RIGHT
  clear-cosmetic-set: DROP
```

### Enable Cosmetic Sets

if set to false cosmetic set button will not be shown to player in cosmetic inventory
this can be configured per player with the help of [cosmin.cosmeticset](./Commands#cosmincosmeticset) permission

```yaml
enable-cosmetic-set: true
```

### Black list materials

list of materials which will not work when placed in cosmetic slots

```yaml
blacklist-materials:
  - TRIDENT
```

### Drop items on death

if set to true players will drop there items present in cosmetic slots on death, this does not include cosmin items

```yaml
drop-items-on-death: true
```