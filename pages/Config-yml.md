# Config.yml

This page will explain evry detail about default config.yml provided by cosmin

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

