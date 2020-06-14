How to create and send all Windows / Windows Types to Player?

```js
let anvil = new WindowPackageHandler(controller, 1, 0, player, "minecraft:anvil", "Anvil");
let beacon = new WindowPackageHandler(controller, 1, 1, player, "minecraft:beacon", "Beacon");
let brewing = new WindowPackageHandler(controller, 1, 4, player, "minecraft:brewing_stand", "Brewing");
let chest = new WindowPackageHandler(controller, 1, 35, player, "minecraft:chest", "Chest");
let container = new WindowPackageHandler(controller, 1, 0, player, "minecraft:container", "Container");
let crafting = new WindowPackageHandler(controller, 1, 0, player, "minecraft:crafting_table", "Crafting");
let dispenser = new WindowPackageHandler(controller, 1, 9, player, "minecraft:dispenser", "Dispenser");
let dropper = new WindowPackageHandler(controller, 1, 9, player, "minecraft:dropper", "Dropper");
let enchanting = new WindowPackageHandler(controller, 1, 0, player, "minecraft:enchanting_table", "Enchanting");
let furnace = new WindowPackageHandler(controller, 1, 3, player, "minecraft:furnace", "Furnace");
let hopper = new WindowPackageHandler(controller, 1, 5, player, "minecraft:hopper", "Hopper");
let villager = new WindowPackageHandler(controller, 1, 0, player, "minecraft:villager", "Traiding");
```

Use `<window>.update();`to open the window on player view or change a slot on opened window.
Use `<window>.addSlot(new Slot(<item_id>, [<count>]));` to set a slot to item

Please Note: Use `JSON.stringify('<name>')` or `'"<name>"'`  for name strings with spaces to prevent a malformed JSON error!