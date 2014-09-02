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

1. name - The name of the food. The name is used in many places. The actual food item will be called "item.kc.[name].name ingame (we will get into localizing this later).

2. food - The food value of the food. Each point represents 1/2 a hunger stick, so a value of 4, for example, would restore 2 entire hunger sticks.

3. saturation - The saturation value of the food. This is a lesser known property that all foods have, and is basically the amount of time after eating this food that you will begin to lose hunger again. Higher values here mean you are more "full" from eating this food. This is the **only** value that can be a decimal.

4. isMeat - Whether the food is a meat. This is a boolean value (either true or false). If a food is defined to be meat, it will not have a seed or a plant generated for it, and it will be able to be fed to wolves.

5. color - The color of the seed for this food. If a seed is generated for this food, it will have the color defined here. The color is an int-converted hex value of 0xRRGGBB. Don't know what that means? Well, basically, you define a hex number to have 6 digits, and separate up those 6 digits into three values that make up a color. For help on defining colors, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Defining-a-Color).

6. makeSeed - If this food is not a meat, you can define this value to false and a seed will not be generated. Useful for things like fruit that you may want to drop from leaves, but not be grown in the ground. This is a boolean value.

7. isEdible - Whether this food can be eaten. Useful for ingredient items (e.g. salt) that aren't edible, but you still want to be used in recipes. This is a boolean value.

8. seedRecipe - Whether to generate a 1-to-1 food to seed recipe for this food. This is a boolean value.

That's all the values for a basic food, but there are some more advanced ones for "dropped" types of food. For details on that, see [here](https://github.com/wyldmods/KitchenCraft/wiki/Advanced-Foods).