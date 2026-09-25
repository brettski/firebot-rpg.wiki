Firebot RPG was built to be as simple as possible on the front end since it is meant to be played through a chat interface. However, the backend is a complex system of mechanics that we'll cover here for anyone wanting to dive deep into the game.
It's important to note that many of the numbers listed here are adjustable by the person running the bot. The owner can rebalance much of the game as they want. So, not all of these numbers may be accurate to your game. These are just the defaults.

# Commands

- **!rpg** - Shows commands you can run.
- **!rpg world** - Shows the current stats of the world.
- **!rpg stats [slot]** - Shows the stats of an item in a specific slot.'
- **!rpg name [name]** - Allows users to rename their characters.
- **!rpg equip [slot]** - Equips the item in a user's backpack into a slot on their character.
- **!rpg job** - Sends the character to do a job.
- **!rpg enchanter [slot] [element]** - Enchants an item in a slot with a level of a specific element.
- **!rpg blacksmith [slot]** - Refines an item in a slot.
- **!rpg trainer [attribute]** - Trains an attribute on the character.
- **!rpg duel [challenge] [username]** - Challenges a user to a duel.
- **!rpg duel accept** - Accepts a duel when a user is challenged.
- **!rpg guild trial** - Shows available trials and their costs.
- **!rpg guild trial [tier]** - Request a trial from the guild at tier level.

---

# How do I start?

1. Run `!rpg job` to start getting gear and money. You'll lose a lot at first until you get some armor and weapons, but don't worry! Every adventurer has to start somewhere.
2. When you find gear, remember your backpack only holds one item! So, do something with it right away if you want to keep it. You can do this by using the `!rpg equip [SLOT]` command. See Equipment Slots listed below.
3. Continue to do this as the job command becomes available to you! This is the core game loop. As buildings upgrade in the world, more commands will become available. 
4. Never be afraid to try any of the commands! If you type one in wrong, it will tell you how to use it correctly.

---

# Stats

There are four main stats in the game: strength, dexterity, intelligence, and health. These are all trained up separately.

- **Strength** (STR) - Benefits heavy weapons, bludgeoning weapons, and partially benefits regular weapons.
- **Dexterity** (DEX) - Benefits finesse weapons, piercing weapons, and partially benefits regular weapons.
- **Intelligence** (INT) - Benefits elemental damage and spells.
- **Health** (HP) - Determines how many hit points you have.

---

# Equipment

Equipment is, well, everything you can equip on your character. This includes all the gear that raises your stats, lets you deal damage, protects you, and more.

## Equipment Slots

All characters in the game have certain equipment slots they're able to equip items to. These slots are:

- **Main Hand** (_main_) - The main hand slot for weapons.
- **Off Hand** (_off_) - The off-hand slot for weapons or shields.
- **Armor** - The armor slot, which contains a full set of whatever armor you're wearing.
- **Class** - Your character's class.
- **Title** - Your character's title.
- **Backpack** - The backpack slot is temporary. When you get loot, it goes to your backpack for you to review before equipping it. _If you get another item, the previous item in the backpack will be discarded. It holds only one item._

## Weapon Properties

All weapons in the game will have at least one weapon property on it. These have special effects in combat.

- **Ammunition** - This is a ranged weapon that must be reloaded to fire. It has penalties when used in melee combat, but most of the time has tremendous range.
- **Finesse** - This weapon will use only **DEX** for its hit bonus and damage bonus.
- **Heavy** - This weapon will use only **STR** for its hit bonus and damage bonus.
- **Light** - This weapon will ignore the innate chance to miss if it's used in the off-hand.
- **Reach** - This weapon can be used at short distances in the approach phase. Reach weapons always have a range of 50.
- **Thrown** - This weapon is treated as a ranged weapon, but typically has short range. It ignores the usual ranged weapon penalties in melee.
- **Two-handed** - This weapon requires both hands to use.
- **Versatile** - This weapon will use your highest stat out of **STR** or **DEX** for its hit bonus and damage bonus.

## Armor Properties

All armor and shields will have armor properties.
- **Heavy** - 50% arcane failure chance, 30ft approach speed, 25% DEX bonus to AC.
- **Medium** - 30% arcane failure chance, 40ft approach speed, 50% DEX bonus to AC.
- **Light** - 0% arcane failure chance, 50ft approach speed, 75% Dex bonus to AC.  

In addition, monsters can wear no armor. In this case, they get: 0% arcane failure chance, 60ft approach speed, 100% DEX bonus to AC.

---

# Enchantments

Enchantments are special effects on items that either increase the damage or defense. These do "elemental" damage in addition to the regular physical damage of the item. You can increase any or all of these.

## Enchantment Types

* Earth
* Wind
* Fire
* Water
* Light
* Darkness

## Weapons

For weapons, every 1 point in an enchantment adds one extra damage of that type. For a dagger roll, if you had 1 point in Fire, it would be 1d4 + 1(Fire).

## Armor

For armor, each 1 point gives you 1 resistance to the damage type. So, if you had one point in Fire and someone dealt one point of Fire damage to you, you'd resist the damage.

## Resisting

Just like elemental damage done with spells, weapon enchantments can also be negated.

---

# Reinforcements

You can take your gear to the blacksmith, if unlocked, to reinforce and improve your gear. This increases the item's quality. 

## Weapons

For weapons, 1 reinforcement point will give an item +1 to hit.

## Armor

For armor and shields, 1 reinforcement point will give +1 to armor class.

---

# Combat

Combat occurs in two distinct phases: a ranged phase followed by a melee phase. The fight continues until one character's HP drops to zero. Each encounter is always one-on-one.

## Ranged Phase

In the ranged phase, we take into account thrown and ranged weapons. This phase occurs before melee combat. If both combatants are using ammunition-based weapons, this phase is a simple shootout to the death. Otherwise, the combatants will close the distance each turn, firing and throwing weapons, until they meet and enter melee combat.

### Approaching

The initial distance between the two characters is determined by finding the longer-range weapon in the combat between them and then selecting a random number between half that value and the maximum value.
The player with the shorter-range weapon will then try to approach the other player, moving at a speed equal to what their armor allows each turn. If they have any ranged weapons, such as thrown items, they will start throwing or shooting them when they get in range.
Once the distance between the characters is zero, the combat shifts to melee.

## Melee Phase

The melee phase uses both main-hand and off-hand items to attack the other player. This is done by rolling a d20 and adding any applicable weapon bonuses. 

### Off-Hand Items

Off-hand items can be either weapons or shields. Shields provide a bonus to defense. Weapons are used to attack each turn but have an innate 25% chance to miss unless they have the light weapon property.

### Ranged Weapons

Ammunition weapons used in melee combat will always have an innate 25% chance to fumble the reload. This balances the fact that these weapons generally hit several times before melee combat begins.

---

# Dueling

Two player characters can fight each other using the dueling system. The dueling system works exactly like regular combat between a player and a monster, and all the same combat rules apply.

There is no benefit or penalty to dueling. Players will not lose health, have to pay for healing, or face any other consequences. It's purely meant to be for fun. However, nothing stops people from dueling for money or holding tournaments.

## Start a duel

`!rpg duel challenge @twich_user_name`

## Accept a duel challenge

`!rpg duel accept`

---

# Magic Spells

Spells operate similarly to standard weapons, primarily differing in their damage profile. They tend to have lower physical damage but significantly higher elemental damage at their core. The properties assigned to spells function identically to those on weapons; for instance, a spell with the "light" property in the off hand will not incur offhand penalties. Additionally, "ammunition" spells necessitate spell components and increased focus, which can lead to casting failures during melee combat.

## Arcane Failure

Besides regular penalties, magic may entirely fail to cast depending on the wearer's armor. For instance, wearing heavy armor results in a 50% chance of failure to cast.  

## Resisting

When you hit an enemy with a spell, they might resist. The defender rolls 1d20 + their INT bonus to beat the spell DC (default 8) plus the attacker's INT bonus. If they succeed, the spell causes no damage.

---

# The Guild Trial

Classes aren't found as loot. They're earned in the guild's trial ring.

    chatter42: !rpg guild trial
    Firebot:   @chatter42, guild trial prices (in coins): basic 1375; rare 2750; epic locked (guild 5); legendary locked (guild 7).
    chatter42: !rpg guild trial rare
    Firebot:   @chatter42, Brambleshanks paid 2750 coins and entered the trial ring against a Hobgoblin bearing the Berserker class. Brambleshanks won in 6 rounds. The guild recognizes them as a Berserker -- claim it with !rpg equip class.
    chatter42: !rpg equip class

1. **Check the prices** with `!rpg guild trial`. The price depends on how strong your character is.
1. **Enter the ring** with `!rpg guild trial [tier]`: `basic`, `rare`, `epic` or `legendary`. You fight a champion wearing a class of that tier.
1. **View the class details** with `!rpg stats backpack`
1. **Claim your class** with `!rpg equip class` if you win.

Higher tiers unlock as the guild is upgraded. A new world has to upgrade its guild once before any trials open.

**Before you enter:** the fee is kept win or lose, and a won class replaces whatever is in your backpack.

---

# World

In this RPG, your actions influence the entire world and other players. Winning battles and performing good deeds increase the world stats, while losing battles can have negative consequences.

## World Stats

* **Happiness** - This is how happy people around the world are right now. The happier they are, the more they'll pay you for jobs.
* **Resources** - This is how many resources the world has access to. This affects prices when purchasing things from stores or for healing.
* **Research** - This is how close the world is to researching new technology. At 100%, a building in the world will be upgraded.

## World Buildings

The world has several buildings that can be upgraded to help everyone in the world.

* **Blacksmith** - Increases the maximum level of refinement items can have.
* **Enchanter**- Increases the maximum level of enchantments items can have.
* **Tavern** - Immediately and significantly boosts happiness.
* **Shipyard** - Immediately boosts resources by a large amount.
* **Guild** - Increases the amount paid by jobs, unlocks new, harder jobs, and provides [trials to earn new classes](#the-guild-trial).
* **Trainer** - Increases the limit on the stats you can train.
