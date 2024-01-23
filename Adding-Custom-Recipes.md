Whether you are developing your own datapack with custom items, or simply want smithing recipes for some other items. You may want to create your own smithing recipes. Luckily, VoxelSmith was developed with this in mind. This guide will teach you how to create a datapack adding your own custom smithing recipes to VoxelSmith!

This guide does expect that you have some amount of experience with data- and resourcepacks. If you fell like you need to learn more about this, there are plenty of tutorials on youtube.





## Choosing your item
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

The tag `voxelsmith:{crafting_item:1b}` is important for marking the item as a crafting component.





## Creating the 3D Model

Next up you will need to create a smithing shape for the item. This is most easily done by simply placing down some metal on an anvil and shaping it with a hammer until you're happy with it. This shape doesn't have to match the shape of the item, but it is recommended to do so if possible.

![dane_axe_head_model](https://github.com/Hexuar/VoxelSmith/assets/97542759/da15cec4-8f99-47ef-b03e-cd75fc66da5e)

To access the model data, run the command `/data get storage voxelsmith:input shape` and copy the output in the game log at `.minecraft/logs/latest.log`. The output will be a list of coordinates looking something like the following.

![dane_axe_head_model_data](https://github.com/Hexuar/VoxelSmith/assets/97542759/494d3f27-023a-4c21-86b0-36a887ab6de9)

Keep the shape you've created in the world for now, as it will come in handy when testing.





## Adding the Recipe

Next up you will need to add the model data you just copied to a recipe. Create a new function file in your datapack (I like to call it `load_recipes`, but you can call it whatever you like), now add the following code:

```
function voxelsmith:add_recipe {recipe:{name:"medieval_armory:dane_axe_head",shape:[],\
metals:[{item:{id:"minecraft:iron_ingot",Count:1b},output:"medieval_armory:smithing/iron_dane_axe_head"}]}}
```

Paste the copied model data into the shape property. Then set the name to whatever you like. I like to use my namespace first, but this name is purely for keeping track of which recipe is which.

The metals property is a list of different outputs depending on what metal is used. I've only gone for iron, but you can add more variants by adding new objects to the list, setting the id to the ingot type (copper, gold, iron or netherite), and setting the output to the relevant loot table for that variant. I've set the loot table to that of the **Iron Dane Axe Head**, as that is the only type I've got.

To add your recipe, create a new directory named `voxelsmith` to your datapack and add the following file at `voxelsmith/tags/functions`, containing the link to your newly created function.

```JSON
{
    "values": [
        "medieval_armory:load_recipes"
    ]
}
```

At this point the recipe should be working, so we can test it by reloading and updating the shape by moving a voxel back and forth with the hammer. Once you've moved the voxel back into position, the shape should dissapear and the item specified in the loot table should be dropped.





## Adding the blueprint

Having a functioning recipe is nice, but without a blueprint it will be very painful to recreate. Thankfully, making a blueprint is quite simple. All you will need to do is add a blueprint item texture and model and give it a loot table looking something like this:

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
                  "text": "Dane Axe Head Blueprint",
                  "italic": false,
                  "color": "white"
                }
              },
              {
                "function": "minecraft:set_lore",
                "lore": [
                  {
                    "text": "Requires 3 Ingots",
                    "color": "gray",
                    "italic": false
                  }
                ]
              },
              {
                "function": "minecraft:set_nbt",
                "tag": "{CustomModelData:2221901,voxelsmith:{blueprint:1b}}"
              },
              {
                "function": "minecraft:set_nbt",
                "tag": "{voxelsmith:{origin:{x:3, y:0, z:3}}}"
              },
              {
                "function": "minecraft:set_nbt",
                "tag": "{voxelsmith:{shape:[{y: 0, z: 1, x: 0}, {y: 0, z: 0, x: 1}, {y: 0, z: 1, x: 1}, {y: 0, z: 2, x: 1}, {y: 0, z: 0, x: 2}, {y: 0, z: 1, x: 2}, {y: 0, z: 2, x: 2}, {y: 0, z: 3, x: 2}, {y: 0, z: 1, x: 3}, {y: 0, z: 2, x: 3}, {y: 0, z: 3, x: 3}, {y: 0, z: 4, x: 3}, {y: 0, z: 2, x: 4}, {y: 0, z: 3, x: 4}, {y: 0, z: 4, x: 4}, {y: 0, z: 5, x: 4}, {y: 0, z: 6, x: 4}, {y: 0, z: 2, x: 5}, {y: 0, z: 3, x: 5}, {y: 0, z: 4, x: 5}, {y: 0, z: 5, x: 5}, {y: 0, z: 6, x: 5}, {y: 0, z: 7, x: 5}, {y: 0, z: 8, x: 5}, {y: 0, z: 9, x: 5}, {y: 0, z: 1, x: 6}, {y: 0, z: 2, x: 6}, {y: 0, z: 3, x: 6}, {y: 0, z: 4, x: 6}, {y: 0, z: 5, x: 6}, {y: 0, z: 6, x: 6}, {y: 0, z: 7, x: 6}, {y: 0, z: 8, x: 6}, {y: 0, z: 1, x: 7}, {y: 0, z: 2, x: 7}, {y: 0, z: 3, x: 7}, {y: 0, z: 4, x: 7}, {y: 0, z: 5, x: 7}, {y: 0, z: 6, x: 7}, {y: 0, z: 7, x: 7}, {y: 0, z: 0, x: 8}, {y: 0, z: 1, x: 8}, {y: 0, z: 2, x: 8}, {y: 0, z: 3, x: 8}, {y: 0, z: 4, x: 8}, {y: 0, z: 5, x: 8}, {y: 0, z: 0, x: 9}, {y: 0, z: 1, x: 9}, {y: 0, z: 2, x: 9}, {y: 0, z: 3, x: 9}]}}"
              }
            ]
          }
        ]
      }
    ]
  }
```

Edit the item lore to reflect the amount of ingots needed to create the shape and set the shape to the model data you copied earlier.

Replace the shape data with the shape data of your 3D model.

The origin data represents where on the anvil the model will be placed. Change this around until the model is as centered as possible.





## Adding the Crafting Recipe

Now that everything else is done, the last step will be to make a ground crafting recipe for finally creating your item. Firstly, create a new folder in your functions folder. I like to call it `ground_recipes`. Then add a function called something like `tick` which will check if the recipe conditions are satisfied every 5 ticks, containing a line for each recipe, checking if all the ingredients are present:

```
execute as @e[type=item,nbt={Item:{Count:1b,tag:{medieval_armory:{iron_dane_axe_head:1b}}}},limit=1] at @s if block ~ ~-1 ~ anvil\
as @e[type=item,nbt={Item:{Count:1b,tag:{medieval_armory:{quarterstaff:1b}}}},distance=..1,sort=nearest,limit=1]\
run function medieval_armory:ground_recipes/iron_dane_axe
```



Then add another function to the `ground_recipes` folder containing code for when the recipe is satisfied. I'm going to call it `iron_dane_axe.mcfunction`.

```
execute store result score #passed voxelsmith.value run function voxelsmith:ground_recipes/generic/anvil
execute if score #passed voxelsmith.value matches 0 run return 0

kill @e[type=item,sort=nearest,limit=1,nbt={Item:{tag:{medieval_armory:{iron_dane_axe_head:1b}},Count:1b}}]

loot spawn ~ ~ ~ loot medieval_armory:iron_dane_axe
```

This function has a line killing each crafting item except for the last one specified in the `ground_recipes/tick` function and then spawns the crafted item.
