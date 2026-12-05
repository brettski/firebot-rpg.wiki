# Developer Guide

This is just a brief guide to several parts of the game to give you an idea of how everything works.

# Building

## Dev

1. Run `npm run build:dev`
1. This will automatically build and copy the script to the firebot scripts folder.

## Release

1. Run `npm run build`  
1. Copy Firebot-RPG.js from `/dist`

## Other

1. Run `npm run validate`
1. Runs lint, typecheck, and tests, then bundles the js file.
1. Firebot-RPG.js is available in `/dist`


# Monsters

Monsters are the creatures that the adventurers will meet along the way and be forced to fight. An example of a creature is below along with what each thing does.

[Aidedd.org](https://www.aidedd.org/dnd-filters/monsters.php)

## Example Monster

```js
{
	id: 1, // (a unique id)
	difficulty: ['easy'], // (the difficulty of this creature)
	name: 'Wolf', // (the name of this creature)
	equipment: {
		armor: false, // (should it have armor?)
		title: false, // (should it have a title?)
		characterClass: false, // (should it have a class?)
		potion: false, // (should it have a potion?)
	},
	bonuses: {
		str: 0, // (This is a percent bonus to str)
		dex: 20, // (This is a percent bonus to dex)
		int: 0, // (This is a percent bonus to int)
		hp: 0, // (This is a percent bonus to hp)
	},
	amount: {
		couple: 'pack of Wolves', // (If the monster power level is a little higher than the user, we'll use this name.)
		many: 'den of Wolves', // (If the monster power level is a lot higher than the user, we'll use this name.)
	},
},
```

# Jobs

Jobs are short adventures that characters undertake to obtain equipment, money, and engage in fights. The basic structure of a job and what each piece does are outlined below. Many of the jobs come from:
 
[Donjon](https://donjon.bin.sh/fantasy/random/)  
[D&D Games](https://www.dndnames.com/gm-tools/side-quest-generator.php?moreNames=)  

## Template Placeholders

These words are replaced in the template with their corresponding text. This allows us to use the user's flavor text in the job text.

- `#name` - Will use the character name if set; otherwise, it'll use the username.
- `#worldName` - Will use the world name from the game settings.
- `#worldType` - Will use the world type from game settings.
- `#citizenName` - Will use the citizen name from the game settings.
- `#currencyName` - The name of the selected Firebot currency.

## Example Job

```js
{
   id: 1, // (A unique ID)
   challenge: 'easy', // (The challenge rating of this mission.)
   template: `A friendly monk wanders by and asks for #name's advice. He's thankful and gives #name a weapon from his cart.`, // (The text that is output to chat)
   encounter: null, // (Can be null, a monster id, or a monster difficulty. This is what the player will fight.)
   loot: {
      item: {
          itemType: 'weapon', // (The type of item they're going to get as a reward.)
          rarity: ['basic', 'rare'], // (The rarity of the item.)
       },
       money: 20, // (The amount of money they'll get.)
    },
   world_tendency: {
      happiness: 1, // (How many points are added to the happiness pool for this cycle.)
      resources: 0, // (How many points are added to the resources pool for this cycle.)
      research: 0, // (How many points are added to the research pool for this cycle.)
  },
}
```

## General Job Guidelines

These are general guidelines for jobs. You don't want an easy job to give away legendary loot, for example.

- **Easy** - Gives around 20 currency, a basic or rare item. Encounters are usually easy difficulty. World tendency is usually one point.
- **Medium** - Gives around 30 currency, a basic, rare, or epic item. Encounters are usually medium difficulty. World tendency is usually 2 points.
- **Hard** - Gives around 40 currency, a rare or epic item. Encounters are usually hard difficulty. World tendency is usually 3 points.
- **Legendary** - Gives around 50 currency, an epic or legendary item. Encounters are legendary difficulty. World tendency is usually 4 points.

# Classes

Classes directly affect player stats, increasing them by a percentage. Each class has bonus points spread across str, dex, and int; each point adds 1% to that stat. Below you'll see the total bonus points for each class rarity. Basic classes have 25 bonus points, while legendary classes have 40. When adding new classes, try to follow this for balance purposes. Classes are mostly pulled from [D&D Classes and sub-classes](https://dungeonsdragons.fandom.com/wiki/List_of_Dungeons_%26_Dragons_5th_edition_character_classes)

- Basic = 25 bonus points
- Rare = 30 bonus points
- Epic = 35 bonus points
- Legendary = 40 bonus points

## Guild trials

Guild trials allow players to earn classes. A guild can reward a player with a class at a tier based on the Guild's level. The player requests a trial from the guild, and the guild produces a monster based on the tier requested with a class of the same tier. If the player wins the battle, the class goes into their backpack to be equipped, if desired. The class is NOT known prior to the battle. The trial fee is spent regardless of whether the player wins. Because of the impact of classes on a player's stats, the trial price is intentionally high. 

### How the cost is calculated

fee = (player highest stat - 9) * (Trial Base Cost) * (tier multiplier) * (calculateShopCost())


Before the shop cost adjustment, the default values for Guild tiers are:

| tier      | raw fee @ stat 10 | min    | raw as % of floor | crossover stat |
|-----------|-------------------|--------|--------------------|----------------|
| basic     | 125               | 500    | 25.0%              | 13             |
| rare      | 250               | 2,000  | 12.5%              | 17             |
| epic      | 500               | 6,000  | 8.3%               | 21             |
| legendary | 875               | 15,000 | 5.8%               | 26             |

# Titles

Titles work similarly to classes and provide a stat boost, increasing the stat by a percentage. These raise stats to a lesser degree than the chosen class. Titles are mostly pulled from [GM Binder](https://www.gmbinder.com/share/-L6RzsJoT6g0Bn8rwTkn)
- Basic = 5 bonus points
- Rare = 10 bonus points
- Epic = 15 bonus points
- Legendary = 20 bonus points
