So, you think you've mastered the basic foods, huh? Alright, well here's some more complicated things you can do to further customize your foods.

These values allow you to define what the foods drop from (blocks and entities) and how many drop.

The following values are string arrays, meaning they are defined as such (where name is animals or blocks):

    "name": ["value1", "value2"]


1. animals - An array of the names of entities that this food drops from. This uses the entity's simple name, such as "Pig", or "Sheep", or "CaveSpider".

2. blocks - An array of the names of blocks that this food drops from. A block name is defined as "name;meta", where name is the string the block is registered under, and the meta is the metadata value of the block in the world. The metadata part is optional (e.g. just "name" is valid) and leaving it out will mean that **ALL** metadata values will drop the item.

The next few values are plain integers

3. minDropped - The minimum amount of food dropped when the block is broken. Any number 0 and above is valid.
4. maxDropped - The maximum amount of food dropped when the block is broken. Any number above 0 is valid.

The number that is actually dropped will be an even random distribution between minDropped and maxDropped.