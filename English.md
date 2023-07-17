# Introduction
The system consists of three actor sheets and four object sheets.

**The actors are :**
* [Character](https://github.com/Zakarik/foundry-mm3/wiki/English#character) : Heroes or villains.
* [Vehicle](https://github.com/Zakarik/foundry-mm3/wiki/English#vehicle) : The vehicles.
* [HQ](https://github.com/Zakarik/foundry-mm3/wiki/English#hq) : Hero/villain HQ(s).

**The items are :**
* [Powers](https://github.com/Zakarik/foundry-mm3/wiki/English#powers) : Powers.
* Modifier: Power modifiers (Extras / Flaws)
* Advantage: Character advantage.
* Equipment: Character equipment.

## Character
### Information
![Informations](https://github.com/Zakarik/foundry-mm3/assets/8583530/c3b0c64c-d125-4c5a-8706-1d47aa642ebb)
1. Real name
2. Hero / villain name
3. Personal details
4. Whether identity is public or secret. Click to switch from one to the other. A secret identity means that people with limited access to the sheet will only see the hero/villain's name, not his or her true identity.
5. Power level.
6. Total power points. You can click on any of these to see the details. There's also a "miscellaneous" section for adding custom expenses if required. If the current (first figure) is higher than the total you have (second figure), the current appears in red.
7. The sheet's navigation bar, with the active tab highlighted.
8. Character image.
9. The character's physical description. Visible to those with limited access to the sheet.
10. Motivations and complications. Click on "Add" to add new ones. You can then enter a title and description for each one.

11. Character history.

### Abilities & Skills
![Caractéristiques & Compétences](https://github.com/Zakarik/foundry-mm3/assets/8583530/876c916b-7017-4a78-b92b-29cf6da524e3)
1. Abilities. Only the "Base" column is used for PP calculation, the "Miscellaneous" column being used for all other bonuses.
2. Skills. The "Total" and "Skills" columns are automatically calculated. The "Rank" column is used to calculate PP. The "Other" column is used for all other bonuses. You can add skills to "Close Combat", "Ranged Combat" and "Expertise" by clicking on the corresponding add buttons. See below for details on _Expertise_. You can make a roll by clicking on the skill name (or on the die symbol for "Close Combat", "Ranged Combat", "Expertise").
3. This is where you enter your starting PPs and the PPs you earn as you go along, which are used to define your total PPs.
4. This is where you enter your remaining Heroism points. Every time you take a wound (a failed toughness roll), you'll put it here and it will be applied as a malus to future toughness rolls.
5. Here are your defenses. The "Total" and "Carac." columns are auto-calculated. The "Points" column is used to calculate PP. The "Miscellaneous" column is used for all other bonuses. Dodge and Parry DDs are auto-calculated.
6. This is where your initiative score and attacks appear. The middle box allows you to add a bonus if required. You can add new attacks manually using the "Add" button. Note that all "Contact Fighting" and "Ranged Fighting" skills will automatically add an attack. See below for details.
7. Strategies and conditions. When you use a strategy, this is where you enter the bonus/malus it gives you. You only need to enter one of the two values, and the second is then auto-calculated. For Conditions, this is where you enter any malus you may have when under attack or for your Effect Ranks.

8. This is where you take a few notes and record the conditions you're suffering from.

***

**EXPERTISE**

![Expertise](https://github.com/Zakarik/foundry-mm3/assets/8583530/c2801100-e689-4f1e-bf64-99b16c279671)

It's formatted exactly like the rest, but with a twist.
You can click on the abilities abbreviation ("INT") to change the linked feature.

**ATTACK**

![Attaque](https://github.com/Zakarik/foundry-mm3/assets/8583530/436c9edc-80b1-4c9c-b6c9-5e31d6ac078b)

The **red insert** shows you what an attack added automatically via a combat skill looks like. You have the name, the Attack score (which comes from the skill), what score to get on the die to make a critical, the power's effect rank and finally the defense roll to defend against the attack. There's also an insert for noting useful details about the attack.

The notebook symbol opens the advanced options, which you can see in the blue insert. In these advanced options, you can change the DD against which the attack is opposed, or set the attack to make no attack roll and display only the defense DD to be beaten (Dodge or Parry). It's also possible to set the basic defense roll score (15 for toughness and 10 for the others, by default), to which the effect rank is added. **Warning **: If you change the defense AFTER setting the base score, the defense roll will be reset to the default score for the new defense.

The **green insert** is an attack added via the "Add" button at the bottom of the attacks. It appears in the same way as a red insert attack, except that the attack is not auto-calculated, and a score must be entered in the box. The trash can on the right can be used to destroy this type of attack.

The notebook symbol opens up a few more options for a customized attack, as you can see in the **yellow insert**. In addition to the above, you can set the name ("To be defined", in the example).

**Good to know: The system supports targeting. In other words, if you target an enemy token on the board during the attack roll, it will indicate whether or not the attack hits. If the attack does hit, the defender and GM will have a button below the roll to directly launch the defense roll entered in the sheet**.

### Powers, Advantages and Equipment
![wiki_5](https://github.com/Zakarik/foundry-mm3/assets/8583530/0d6f4674-a653-47e5-a3c1-f4fb348d3c80)

1. The presentation of a standard power. All information is visible, and you can send it into the chat room using the button with the dice symbol. This will also automatically generate an effect test. In Extras and Defects, when there are any, you can see a small i symbol next to it, which gives you access to the modifier description when you move your mouse over it.

1. This is an alternative power. In addition to the standard information, it has a drop-down list ("Main power: Choose" in the example), which allows you to associate it with another power. This will only work if the true total cost of the power (minus the alternative effect, which costs 1) is less than or equal to the main power you choose. The effect this will have on presentation is simple: an alternative power will be placed directly after its main power. There is no limit to the number of alternative powers assigned to a main power.

2. It is a dynamic power. It can be alternative or not, i.e. you can choose a main power (still via drop-down list, it's "Main power" in the example), which will make it a dynamic alternative power, with the same restrictions as above. If no other main power is chosen, this makes the power a main power, and alternative powers can be assigned to it. The special feature is that it also has a box to the right of "Rank:" which allows you to vary its rank up to a maximum cost either, depending on whether it's a main power or not, equivalent to its own cost or equivalent to the cost of its main power.

3. These are advantages, with their description and rank.

4. Equipment, with cost. On the right, there's a tally of the Equipment Points used, with the current / maximum available.

### Import

![wiki_6](https://github.com/Zakarik/foundry-mm3/assets/8583530/1897e682-7a33-4d32-b4a8-5037858148e3)

Allows you to select an XML file exported from Hero Lab for import into the sheet. Be sure to read the important red warning.

Linked HQs and Vehicles will be imported as independent sheets, in addition to appearing in equipment.

There are also a few important details to note:

Ability attacks that have no combat skill will be partially imported. It will then be necessary to set the defense targeted by the attack (Parry or Dodge), or if the power does not make an attack roll.

It will also be necessary to select the defense used for the defense roll. By default, robustness will be used.

For importing vehicles and HQs: equipment is classified under special features, and features cannot be imported, and must be added by hand.

## Vehicle

![vehicule](https://github.com/Zakarik/foundry-mm3/assets/8583530/29a0b68f-d0f7-4c40-b9dc-68a93c93f082)

The first tab is similar to, but simpler than, the character tab, so I'm only going to focus on the second tab.

1. The total cost of the vehicle, calculated automatically (with details accessible by clicking on it).

2. Vehicle characteristics. Only the "Rank" column is used to calculate the cost, the miscellaneous column is for the various bonuses and the base is auto-calculated according to size.

3. The place to indicate the cost of the basic movement effect.

4. The size of the vehicle, which determines the basis of the characteristics. This is a drop-down list.

5. Vehicle features, with cost to be entered at top left.

6. Whether the vehicle has powers. Works in the same way as for characters.

## QG

![qg](https://github.com/Zakarik/foundry-mm3/assets/8583530/83094e1d-6ade-4754-b644-d98660886efa)

Very similar to the vehicle, except that only the size (always a drop-down list), toughness and features are included.

The cost is also automatically calculated.

## Powers

![pouvoirsstandard](https://github.com/Zakarik/foundry-mm3/assets/8583530/2d1b612d-b432-47bc-923f-1add74e1f445)

1. Name

2. Type. This is a drop-down list.

3. Whether standard, alternative or dynamic power.

4. Descriptors. You can add descriptors by clicking on the "Add" button.

5. RP description.

6. Technical details.

7. Image.

8. Actions, scope and duration. These are all drop-down lists.

9. Power cost. The boxes that can be modified are Rank, PP/Rank Base and Miscellaneous. If the PP/Rank drops to 0 or below, it automatically becomes 1:2, 1:3, 1:4, etc., i.e. if the PP/Rank drops to 0 or below, it automatically becomes 1:4. This means that, if we look at the example, 2 rank points will cost 1PP (see manual for detailed rules).

10. Extras and Flaws (can be added with the + at the top right of each insert). There are their costs and two buttons: **Fixed**, this is a fixed cost which is added to the cost of the power (or reduces the cost of the power for Defects). **Per Rank**, this is a cost that increases the power's Per Rank cost (or decreases it for Defects). Both buttons can be selected at the same time for a **Fixed Cost Per Rank**, meaning that the Extras/Defect has ranks, and these are added as a fixed cost to the power. (See manual for details).

### Alternative

![pouvoiralternatif](https://github.com/Zakarik/foundry-mm3/assets/8583530/c0612607-29d4-4567-9afd-b57c1485187f)

An alternative power is virtually identical to a standard power, except for the Cost box.

You'll see a "Theoretical total cost" and a "Final total cost". The total theoretical cost is the cost of the power (including the cost of the alternative effect, i.e. "1"), while the total final cost is 1, as an alternative power always has a cost of "1".

### Dynamics

![pouvoirdynamique](https://github.com/Zakarik/foundry-mm3/assets/8583530/a319f3aa-9340-4d4a-bc17-11dc6ed820e7)

A dynamic power is, once again, virtually identical to a standard power, except for the Cost box.

You'll see a "Total cost (primary)" and a "Total cost (secondary)". The main total cost corresponds to the cost of the power if it is a main power, i.e. it has a basic modifier of 1, corresponding to a simple dynamic power.

The secondary total cost corresponds to the cost of the power if it is an alternative power of a range, i.e. "2", as it is then an alternative dynamic power.