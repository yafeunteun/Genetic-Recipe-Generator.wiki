Welcome to the Genetic-Recipe-Generator wiki!

# What is this?
Genetic-Recipe-Generator is an attempt to automatically create a menu (A list of ingredient with the amount associated) given a list of ingredients and a target nutrient profile. The genetic algorithm is strongly inspired from [Nick's](https://github.com/nick/genetic-soylent)(Thank you Nick).

# How it works
Generate 100 menus, each menu containing a random amount of each ingredient.
Score each menu based on how close all the nutrients are to 100%.
Sort the menusfrom best to worst.
On each subsequent 'generation', the following happens:

Remove the worst 30 menus from the list
Create 30 new Child menus containing ingredient amounts taken from two randomly selected Parent menus.
Ingredient amounts in each Child can also be mutated if the 'mutation probability' is met.
A mutation works by taking a random ingredient and increasing or decreasing the amount defined by the 'mutation multiplier'. For example, a mutation multiplier of 0.1 will increase or decrease the amount of an ingredient by 10%.
Finally, we re-calculate the scores for each menu, sort them, and show the best one in the table.

# Example 

Here is an example of what the program is currently able to do : 
Given a list of Ingredients (here Baking Cocoa, Flaxseed, Olive oil, Blanc d'oeuf, Oat Flower, Brown Sugar) 
and a target nutritional profile (ie your daily requirements in terms of calories, proteins, fats, ...), the program computes (see above how) a menu that matches the best. 


Menu at Generation 999

total: fats: 65.02811
calories: 1985.8655
carbs: 99.07719
proteins: 237.31575

amounts: {
* Baking Cocoa=449g, 
* Flaxseed=273g, 
* Olive oil=24ml, 
* Blanc d'oeuf=18 UI, 
* Oat Flower=20g, 
* Brown Sugar=2g
}

targetProfile: 
fats: 65.0
calories: 2000.0
carbs: 100.0
proteins: 235.0

=> completenessScore : 0 ( <=> 100%).

# Next objective
The next objective is to use the database from the [USDA](http://ndb.nal.usda.gov/ndb/) for the ingredients and their nutritional informations. Currently we're able to download the whole database as html files (it takes hours... ;)) and to convert each html file into a serialized Ingredient object written in an xml file. The program allowing to convert will be available on this repository soon (3-4 days at most from today 05/10/2014), I've coded all day long I'm tired ;)