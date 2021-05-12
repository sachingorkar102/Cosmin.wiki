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
    <br>Example:
    `display: "&cFancy Helmet"`

* lore:
  * this is a list of strings which determines lore of given item
  * supports color codes
  <br> Example: 
  ```yaml
  lore:
  - "&aLine 1"
  - "&7Line 2"
  ```

* permission:
    * if permission string is used, player requires the specified permission to view the item in respective wardrobe slot
    <br>Example: `permission: perm.vip`

* **options**:
    * this is a special section which comes with various sub-options, some are only valid for specific material types
    * all available options are given below
    * 
    * `enchanted`:
      * if set to true the item will have an enchanted item type glint
    * `color`:
      * valid for potions and leather armor
      * valid color can be either [RGB](https://www.w3schools.com/colors/colors_rgb.asp "RGB Calculator") like `100,100,100` value or <br>[Color](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html "Color") like `RED` value
    * `texture`:
      * valid only for PLAYER_HEAD item
      * sets the texture of player head
      * takes a base64 value which can be found in `value` section of [minecraft-heads.com](https://minecraft-heads.com/custom-heads/decoration/43744-aquarium) site
      ![Value](https://cdn.discordapp.com/attachments/756500053161672809/841905168504717362/Screenshot_from_2021-05-12_10-34-42.png)
      ![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")