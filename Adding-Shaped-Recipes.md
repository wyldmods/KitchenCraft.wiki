When you first launch the game, your shapedRecipeAdditions.json file will look like this:

    {"recipes":
        [
                
        ]
    }

Shaped recipes have three values.

|   Value   |    Type    |     Description    | Default |
|-----------|:----------:|--------------------|:-------:|
|   input   |2D String Array| The input for the recipe. This is a 2D array for items, meaning it is defined as `[["item1", "item2"], ["item3", "item4"]]`. | **REQUIRED**
|  output   |   String   | The output of the recipe. | **REQUIRED**
|outputAmount|  Integer  | The amount of items this recipe outputs. | 1

To add a shaped recipe, you must define a grid of items to use. For help defining items, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Defining-an-Item).

Here is an example of a recipe that takes a 3x3 of iron ore to make a gold ore:

    {"recipes":
        [
            "input": [["oreIron", "oreIron", "oreIron"], 
                      ["oreIron", "oreIron", "oreIron"], 
                      ["oreIron", "oreIron", "oreIron"]],
            "output": "oreGold"
        ]
    }

The line breaks aren't necessary, but they help to visualize the grid of the recipe. A recipe doesn't need to be exactly 3x3 of course, here's the same recipe but using a 2x2 of iron ore.

    {"recipes":
        [
            "input": [["oreIron", "oreIron"], 
                      ["oreIron", "oreIron"]],
            "output": "oreGold"
        ]
    }

Finally, you do not need to define blank spaces in your recipe, they will be filled in automatically. Here is an example of a hoe recipe made of copper: 

    {"recipes":
        [
            "input": [["ingotCopper", "ingotCopper"], 
                      ["stickWood"                 ],
                      ["stickWood"                 ]],
            "output": ""
        ]
    }

Once again, the formatting is optional but helps to visualize the recipe. As you can see, the second two string arrays only hold one string, yet this recipe is valid.