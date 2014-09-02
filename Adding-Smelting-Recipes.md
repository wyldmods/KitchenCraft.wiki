Smelting recipes are perhaps the simplest thing you can add, one thing turns into another, easy!

Your default smeltingAdditions.json file will look like this:

    {"smelting":
        [
                
        ]
    }

You define the recipes inside the brackets. There are 4 values a smelting recipe has:

1. input - A string value. The item used in the input of the recipe.

2. output - A string value. The item used in the output of the recipe.

3. outputAmount - An integer value. The amount of items this recipe will output.

4. xp - An decimal value. The amount of xp this smelt will give the player.

For help defining items by strings, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Defining-an-Item)