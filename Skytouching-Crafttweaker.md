Ya yeet

Crafttweaker for the skytouching mechanic. This is a crafting mechanic in Incorporeal used for crafting cygnus items, but you can do whatever you want with it. The gist of it: if you throw an item a few blocks up past the height limit, it crafts into a different item. There is also a non-1:1 aspect: the higher you send the item above the height limit before the item begins to descend, the more items you will get as a bonus.

So for example, if you bounce an item a few blocks past the limit using a slime block, you'll get one output item. But if you send the item even higher using e.g. a Messenger Influence lens, you'll get *four* output items - a 4x multiplier.

Class to import from ZenScript: `mods.incorporeal.Skytouching`

The Java class that specifies this zenclass, if you want it: `quaternary.incorporeal.compat.crafttweaker.CTSkytouching`

### `Skytouching.addRecipe(IItemStack out, IIngredient in)`

* Add a skytouching recipe between two items.
* The default parameters are used: 260 minimum Y, 300 maximum Y, 4x multiplier for reaching maximum Y.
* "new" format transformers are usable on the input item. (No regular transformers because they use a player - i.e. you can use `transformReplace` but not `giveBack`.)

### `Skytouching.addRecipe(IItemStack out, IIngredient in, int minY, int maxY, int multiplier)`

Same as above but you can configure the Y settings!

Be careful about setting minY too low - the lower the threshold, the fewer items the game can early-reject from skytouching recipes (= more lag overall.)

### `Skytouching.remove(IItemStack removalTarget)`

Removes all recipes with that item as input.

### `Skytouching.removeAll()`

Removes all skytouching recipes.