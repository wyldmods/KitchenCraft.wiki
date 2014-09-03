Smelting recipes are perhaps the simplest thing you can add, one thing turns into another, easy!

Your default smeltingAdditions.json file will look like this:

    {"smelting":
        [
                
        ]
    }

You define the recipes inside the brackets. These are the values a smelting recipe has:

|   Value   |    Type    |     Description    | Default |
|-----------|:----------:|--------------------|:-------:|
|   input   |   String   | The item used in the input of the recipe. | **REQUIRED**
|   output  |   String   | The item used in the output of the recipe.| **REQUIRED**
|outputAmount| Integer   | The amount of items this recipe will output. | 1
|    xp     |  Decimal   | The amount of xp this smelt will give the player. | 0.0

For help defining items by strings, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Defining-an-Item)