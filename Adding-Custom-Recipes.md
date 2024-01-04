Whether you are developing your own datapack with custom items, or simply want smithing recipes for some other items. You may want to create your own smithing recipes. Luckily, VoxelSmith was developed with this in mind. This guide will teach you how to create a datapack adding your own custom smithing recipes to VoxelSmith!

This guide does expect that you have some amount of experience with data- and resourcepacks. If you fell like you need to learn more about this, there are plenty of tutorials on youtube.

### Choosing your item
![iron_dane_axe_showcase](https://github.com/Hexuar/VoxelSmith/assets/97542759/5f98c065-2747-4aa9-a2a2-e9a94167871a)

For this guide I'm going to be creating a custom smithing recipe for a custom item: the **Iron Dane Axe** shown above. However, I don't intend on creating a recipe for the entire axe, that would be silly. Instead I'm going to be adding an **Iron Dane Axe Head** item to serve as a crafting component.

If your item consists of multiple metal parts, such as a sword. You can split it up into multiple components, such as the pommel, crossguard and blade.

Once you've created the texture and model for the item, it's time to make a loot table for it, which should look something like this:
```JSON
{
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:command_block",
          "functions": [
            {
              "function": "minecraft:set_name",
              "name": {
                "text": "Iron Dane Axe Head",
                "italic": false,
                "color": "white"
              }
            },
            {
              "function": "minecraft:set_lore",
              "lore": [
                {
                  "text": "Combine With:",
                  "italic": false,
                  "color": "gray"
                },
                {
                  "text": "1 Quarterstaff",
                  "italic": false,
                  "color": "blue"
                }
              ]
            },
            {
              "function": "minecraft:set_nbt",
              "tag": "{CustomModelData:2221900,voxelsmith:{crafting_item:1b}}"
            }
          ]
        }
      ]
    }
  ]
}
```
The lore is there to tell players how to craft your item from this component. In my case I've filled in **1 Quarterstaff** since that is the item I want to combine with the axe head in order to craft the axe.

The tag `voxelsmith:{crafting_item:1b}` is important for later.

### Creating the 3D Model