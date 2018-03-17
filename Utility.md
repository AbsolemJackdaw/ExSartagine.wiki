# Ore Dictionairy Entries 

As many other food mods, I also register my foods under certain categories of the OreDict to enable inter mod compatibility.  

[awesome link to the section in my code where I add them](https://github.com/ArtixAllMighty/ExSartagine/blob/master/src/main/java/subaraki/exsartagine/item/ExSartagineItems.java#L156-L172)  

For the lazy people :   
```		OreDictionary.registerOre("egg", boiled_egg);
		OreDictionary.registerOre("ingredientEgg", boiled_egg);
		OreDictionary.registerOre("cropVegetable", boiled_potato);
		OreDictionary.registerOre("cropVegetable", boiled_beans);

		OreDictionary.registerOre("foodFlour", flour);
		OreDictionary.registerOre("dustFlour", flour);
		OreDictionary.registerOre("dustSalt", salt);
		OreDictionary.registerOre("itemCheese", curd);
		OreDictionary.registerOre("ingredientCheese", curd);
		OreDictionary.registerOre("itemYeast", yeast);
		OreDictionary.registerOre("foodDough", dough);
		OreDictionary.registerOre("foodDoughFlat", pizza_dough);
		OreDictionary.registerOre("foodDoughBread", bread_dough); //food registry for pan slot

		OreDictionary.registerOre("itemNoodles", dry_strings);

 ```
# Craft Tweaker  

Ex Sartagine Now supports Craft Tweaker ! 

to add a pot recipe :  
``mods.exsartagine.addPotRecipe(<modid:inputitem>,<modid:outputitem>);``  

to add a pan recipe :  
``mods.exsartagine.addPanRecipe(<modid:inputitem>,<modid:outputitem>);``  

to add an item / ore to smelt in the smelter :  
``mods.exsartagine.addSmelterRecipe(<modid:inputitem>);``  

the output item will be determined by the registered furnace recipes
  

Dont like a smelter entry ?  
``mods.exsartagine.removeSmelterRecipe(<modid:inputitem>);``  

