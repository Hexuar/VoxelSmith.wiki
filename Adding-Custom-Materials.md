After playing around with [custom recipes](https://github.com/Hexuar/VoxelSmith/wiki/Adding-Custom-Recipes) for a while, you may feel limited in the amount of materials you can use. Don't fret! In this guide I'll show you how you can add your very own material to Voxelsmith!

This guide does expect that you have some amount of experience with data- and resourcepacks. If you feel like you need to learn more about this, there are plenty of tutorials on youtube.

## Adding your material
Adding materials is really simple. All you have to do is create a new function in which to load all your materials (I like to call it load_materials, but you can name it whatever you like) and add the following command

```MCFUNCTION
function voxelsmith:add_material {id:"namespace:emerald",material:{item:{id:"minecraft:emerald"},type:0,color_palette:[8582829,4322180,1564002,1557828,1748533,1873961]}}
```
`id` is the unique identifier for your material. I recommend prefixing it with your namespace ("test:" in this case),
`material` is the item to use for your material,
`type` can either be 0 or 1 and specifies if the item should be heated or not and
`color_palette` specifies the voxel colors to use if the item is not heated.

Now, add this function to the `voxelsmith:tags/function/load_materials.json` function tag like so

```JSON
{
    "values": [
        "namespace:load_materials"
    ]
}
```


The only other thing you need to do is to specify whether to use the material for smithing or knapping, which is done by simply adding the item id to either `voxelsmith:tags/item/knapping_materials.json` or `voxelsmith:tags/item/smithing_materials.json`.
