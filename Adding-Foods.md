After first launch, your foodAdditions.json file will look something like this: 
    
    {"foods":
    	[
    		
	    ]
    }

Your entries will go in-between the brackets. All values for foods have a default value, so it is perfectly legitimate to define a food as such: 
    
    {"foods":
    	[
    	    {}
	    ]
    }

This will give you a food ingame called "null". That's not very interesting though, so let's move on to the values you can define: 

|   Value   |       Type       |    Description   | Required? |
|-----------|:----------------:|------------------|:---------:|
|   name    |      String      | The name of the food. The name is used in many places. The actual food item will be called "item.kc.[name].name" ingame (we will get into localizing this later). | **No**<br>Default: "null"
|   food    |      Integer     | The food value of the food. Each point represents 1/2 a hunger stick, so a value of 4, for example, would restore 2 entire hunger sticks. | **No**<br>Default: 4
| saturation|      Decimal     | The saturation value of the food. This is a lesser known property that all foods have, and is basically the amount of time after eating this food that you will begin to lose hunger again. Higher values here mean you are more "full" from eating this food. | **No**<br>Default: 0.2
|   isMeat  |      Boolean     | Whether the food is a meat. If a food is defined to be meat, it will not have a seed or a plant generated for it, and it will be able to be fed to wolves. | **No**<br>Default: false
|   color   |      Integer     | The color of the seed for this food. If a seed is generated for this food, it will have the color defined here. The color is an int-converted hex value of 0xRRGGBB. For help on defining colors, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Defining-a-Color). | **No**<br>Default: 0xFFFFFF (white)
|  makeSeed |      Boolean     | If this food is not a meat, you can define this value to false and a seed will not be generated. Useful for things like fruit that you may want to drop from leaves, but not be grown in the ground. | **No**<br>Default: true
|  isEdible |      Boolean     | Whether this food can be eaten. Useful for ingredient items (e.g. salt) that aren't edible, but you still want to be used in recipes. | **No**<br>Default: true
| seedRecipe|      Boolean     | Whether to generate a 1-to-1 food to seed recipe for this food. | **No**<br>Default: true

That's all the values for a basic food, but there are some more advanced values for more customized foods. For details on that, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Advanced-Foods).