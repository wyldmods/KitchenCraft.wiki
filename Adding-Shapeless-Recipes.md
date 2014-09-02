When you first launch the game, your shapelessRecipeAdditions.json file will look like this:

    {"recipes":
        [
                
        ]
    }

Shapeless recipes have three values.

1. input - This is a string array for items, meaning it is defined as `["item1", "item2"]`.

2. output - This is a string representing the output of the recipe.

3. outputAmount - This is an integer for the amount of items this recipe outputs.

For help defining items, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Defining-an-Item).

Here is an example of a recipe that takes 2 iron ingot and turns it into 1 gold ingot:

    {"recipes":
        [
            "input":["ingotIron", "ingotIron"],
            "output":["ingotGold"] 
        ]
    }

Pretty simple right? Just remember that a shapeless recipe cannot contain more than 9 items.