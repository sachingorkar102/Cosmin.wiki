This page will explain you how to create a cosmin item and all options to configure it

These items are created under plugins/Cosmin/items folder, in YAML syntax.
You can make any number of files in the Items folder, and they can be named anything you like as long as the file ends in .yml.
items folder also contain a example-items.yml which we will examine to understand the items syntax.

these are all options available to create a item
```yaml
internal_itemname:
    id:
    type:
    hide:
    display:
    lore:
    permission:
    options:
    enchantments:
    flags:
    firework:
```

### Breaking down the options

* internal_itemname:
    * This string will determine how your item is referenced internally in Cosmin which will be used in commands and making sets
    * Must be alphanumerical and is case sensitive with no spaces allowed.

* id:
    * this is the id or Material type  for item
    * the string should all be in capital letters
    * All valid item id can be found on [Spigot javadocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
    Example:
    `id: DIAMOND_HELMET`

* type:
    * this determines which wardrobe slot this item will go in
    * valid slot types are `HEAD,CHEST,LEGS,FEET,OFFHAND`
    * defaults to `HEAD` if not used     

* hide:
    * this option is usefull for creating items for set only
    * if set to true the item will not be shown in wardrobe gui

* display:
    * this string determines the display name of item
    * supports color codes
    Example:
    `display: "&cFancy Helmet"`      
