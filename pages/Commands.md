## Commands

This page shows all commands and their detailed description

Note for argument usability

`[]`: Mandetory
`()`: Optional

### Overview

* [`/cosmetics`](./Commands#cosmetics)
* [`/cosmin reload`](./Commands#cosmin-reload)
* [`/cosmin view [player_name]`](./Commands#cosmin-view)
* [`/cosmin clear [player_name]`](./Commands#cosmin-clear)
* [`/cosmin equip [slot_type] [item_name] [player_name] (forceequip) (replace)`](./Commands#cosmin-equip)
* [`/cosmin dequip [slot_type] [player_name]`](./Commands#cosmin-dequip)
* [`/cosmin help`](./Commands#cosmin-help)

---

* #### `/cosmetics`
    * **Description:**
    Opens cosmetic gui
    Aliases for this command are configurable in [config.yml](./config.yml#Aliases)
    * **Permission:** 
    cosmin.command.cosmetics

* #### `/cosmin reload`
    * **Description:**
    Reloads all config files
    * **Permission:** 
    cosmin.command.reload

* #### `/cosmin view`
    * **Description:**
        Opens specified player's cosmetic gui

        the player should be online
    * **Args:**
        * `[player_name]`: the name of player whose gui has to be opened
    * **Permission:** 
    cosmin.command.view
    * **Example:**
    `/cosmin view sachingorkar`

* #### `/cosmin clear`
    * **Description:**
        Clears player data of specified player from player-data.json and MySQL(if connected)

        the player should be online
    * **Args:**
        * `[player_name]`: the name of player whose data will be clear
    * **Permission:** 
    cosmin.command.clear
    * **Example:**
    `/cosmin clear sachingorkar`   

* #### `/cosmin equip`
    * **Description:**
        Equips the given item at specified slot and specified player
        
        the player should be online
    * **Args:**
        * `[slot_type]`: the fake armor slot where the item goes
        * `[item_name]`: internal name of item,the item should be a cosmin item
        * `[player_name]`: player name whose equipment will be altered
        * `(forceequip) true/false`: weather or not to set the item as forced item,if set to true player will not able to remove/clear this item until /dequip is called or player has cosmin.forceequip.remove permission
    * **Permission:** 
    cosmin.command.equip
    * **Example:**
    `/cosmin equip HEAD Red-Helmet sachingorkar true true`

* #### `/cosmin dequip`
    * **Description:**
    Equips the given item at specified slot and specified player     
    the player should be online
    * **Args:**
        * `[slot_type]`: the fake armor slot where the item goes
        * `[item_name]`: internal name of item,the item should be a cosmin item
        * `[player_name]`: player name whose equipment will be altered
        * `(forceequip) true/false`: weather or not to set the item as forced item,if set to true player will not able to remove/clear this item until /dequip is called or player has cosmin.forceequip.remove permission
    * **Permission:** 
    cosmin.command.equip
    * **Example:**
    `/cosmin equip HEAD Red-Helmet sachingorkar true true`     

    

