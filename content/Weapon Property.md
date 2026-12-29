![[Work in Progress]]

A [[Weapon]] can have multiple properties that influence how it is used and what it can do. Here is a complete list of weapon properties.

| Weapon Property                                    |
| -------------------------------------------------- |
| [[Accurate.md\|Accurate]]       |
| [[Ammunition.md\|Ammunition]]   |
| [[Charging.md\|Charging]]       |
| [[Deadly.md\|Deadly]]           |
| [[Defensive.md\|Defensive]]     |
| [[Entangling.md\|Entangling]]   |
| [[Finesse.md\|Finesse]]         |
| [[Heavy.md\|Heavy]]             |
| [[Intricate.md\|Intricate]]     |
| [[Light.md\|Light]]             |
| [[Loading.md\|Loading]]         |
| [[Metallic.md\|Metallic]]       |
| [[Penetrating.md\|Penetrating]] |
| [[Quickdraw.md\|Quickdraw]]     |
| [[Ranged.md\|Ranged]]           |
| [[Reach.md\|Reach]]             |
| [[Special.md\|Special]]         |
| [[Thrown.md\|Thrown]]           |
| [[Two-Handed.md\|Two-Handed]]   |
| [[Versatile.md\|Versatile]]     |
| [[Vicious.md\|Vicious]]         |

---

#keyword

[Open App](https://reddit.onelink.me/MRHZ?deep_link_value=https%3A%2F%2Fwww.reddit.com%2Fr%2Fdndnext%2Fcomments%2Fpdvwac%2Fbuildablade_workshop_a_custom_weapon_crafting%2F\&base_url=%2Fr%2Fdndnext%2Fcomments%2Fpdvwac%2Fbuildablade_workshop_a_custom_weapon_crafting%2F\&ob_post_id=t3_pdvwac\&mweb_loid_enc=v1%3AlluDlCafnvoOy3gSpbcl97nRoCvotOgET24ZdwQcDukBCpy2i34-MJI\&mweb_loid_created=1786279488424\&referrer_domain=www.reddit.com\&referrer_url=%2Fr%2Fdndnext%2Fcomments%2Fpdvwac%2Fbuildablade_workshop_a_custom_weapon_crafting%2F\&pid=xpromo\&c=no_amp_test\&af_channel=xpromo\&af_keywords=no_amp\&af_sub1=mweb3x\&af_sub4=top_nav_get_app\&af_sub2=top_nav_get_app)

\[

![](https://styles.redditmedia.com/t5_2vbgl/styles/communityIcon_47xlywkzsy7b1.png?width=96\&height=96\&frame=1\&auto=webp\&s=f8d2462d2e62a54a1a1272b6d2e8e98dff26e694)

Go to dndnext]\(https://www.reddit.com/r/dndnext/)

[r/dndnext](https://www.reddit.com/r/dndnext/)5y ago

[SkjaldbakaEngineer](https://www.reddit.com/user/SkjaldbakaEngineer/)

# Build-A-Blade Workshop: a custom weapon crafting system for DMs and players alike that enables your blade to scale with your skill. Balance feedback appreciated.

I'd assume most people here are aware of the system used for 5e weapon design as-is. The general gist is that they start at 1dX, and gain or lose tiers of damage die as they gain beneficial and detrimental traits. This is just a codification and expansion of that concept to make it accessible for DMs and, if they're willing, the players in their campaign.

_Disclaimer: with the numbers on this concept as-is, martials see a small bump in strength early in the game, which scales into a drastic bump later on, assuming they invested heavily into their attacking stat._

## The Dice

Every weapon is given a number of points with which it can be made, 6 for simple weapons and 10 for martial weapons. With these points, you can purchase damage die of the weapon, and spend any leftover points on traits for the weapon. The damage die go as follows:

|_Damage Die_|_Average Damage_|_Point Cost_|
|---|---|---|
|1d2|1.5|2|
|1d4|2.5|4|
|1d6|3.5|6|
|1d8|4.5|8|
|2d4|5|9|
|1d10|5.5|10|
|1d12|6.5|12|
|2d6|7|13|
|3d4|7.5|14|
|2d8|9|17|
|4d4|10|18|
|3d6|10.5|20|

And so on and so forth. The important thing to keep in mind is that the point cost of any damage die is this equation:

**(Damage Die Average Roll - 0.5 ) \* 2 = Point Cost.**

With that, any damage die you want can be stuffed in (even a d20, if you're feeling brave!). Now, we may be over our maximum number of points already, or we may be at 1 (looking at you, blowgun), so let's get into the _other_ thing points are spent on, which are weapon traits.

## The Traits

You have up to your maximum number of points to spend on weapon traits. Now, the two most important ones, and the reason I included damage dice above 1d12 on the above table, are these two:

**Heavy (I):** Grants 1 Point. _You may not wield this weapon if your Strength score is lower than 13._

**Heavy (II):** Grants 2 Points. _You may not wield this weapon if your Strength score is lower than 15._

**Heavy (III):** Grants 3 Points. _You may not wield this weapon if your Strength score is lower than 17._

And the pattern repeats. For every 2 points higher the requirement goes, the points granted go up by 1. This can extend above 20 if you're playing a high magic campaign and the opportunity presents itself, which I find to be both fun and a good thing- a person wearing a belt of storm giant strength _could_ probably wield a massive weapon that no normal person ever could.

The counterpart to our first friend is:

**Skilled (I):** Grants 1 Point. _You may not wield this weapon if your Dexterity score is lower than 13._

**Skilled (II):** Grants 2 Points. _You may not wield this weapon if your Dexterity score is lower than 15._

Same pattern ensues here, with an eventual **Skilled (III)** and so on and so forth. 

What this does is effectively scale martials' weapons' capabilities as they level up and increase their physical stats, enabling them to upgrade their weapons as they get higher and higher level with their choice in mechanics or raw damage. Speaking of mechanics, I'll get into the actual weapon traits now, with two more clarifications:

-_If a trait is stackable, it can be taken more than once, costing the same points and granting the same benefits each time._

-_If a trait can be taken inversely, then you can take the opposite of whatever benefit it grants and regain the points it costs._

**Accurate:** Costs 3 Points. _You gain a +1 bonus on your attack rolls with this weapon. This trait is stackable and can be taken inversely._

**Ammunition:** Grants 1 Point. _You must consume ammunition to make attacks with this weapon. The ammunition type and cost are dependent on the weapon used._

**Bypass:** Costs 1 Point. _If the target of your attack is holding a shield, you ignore the AC that it grants them._

**Charge:** Costs 1 Point. _If you move more than 20 feet towards an enemy, you gain advantage on your next attack roll against them and may shove as part of that attack._

**Deadly:** Costs 2 Points. _You gain a +1 bonus to your damage rolls made with this weapon. This trait is stackable and can be taken inversely._

**Demolish:** Costs 1 Point. _Your attacks with this weapon against objects always critically strike and always deal maximum damage with their dice rather than rolling._

**Finesse:** Costs 2 Points. _You may use your Dexterity modifier in place of your Strength modifier for attack and damage rolls with this weapon._

**Guard:** Costs 3 Points. _While wielding this weapon and no other weapons or shields, you gain a +1 bonus to AC. This bonus may be taken inversely, but its AC penalty applies regardless of what is held in the other hand._

**Lacerate:** Costs 3 Points. _This weapon deals 1d4 additional damage to a target who has already been hit by a_ _**Lacerate**_ _weapon this turn._

**Light:** Costs 3 Points. _For each_ _**light**_ _weapon you are wielding, you gain a +2 bonus to attack rolls with your off-hand weapon._

_Note: this is designed for use with my two-weapon fighting rules, which are that while after attacking with your main hand weapon, and once more for every 2 additional main hand attacks made, you may make an additional attack with your off hand weapon as a free action. To compensate, you suffer a -2 penalty to your attack and damage rolls with your main hand weapon and a -6 penalty to your attack and damage rolls with your off hand weapon, which would be reduced to -2 if both weapons were light._

**Loading:** Grants 3 Points. _Because of the time required to load this weapon, you can fire only one piece of ammunition from it when you use an action, bonus action, or reaction to fire it._

**Oversize:** Grants 8 Points. _Drawing this weapon requires both your action and bonus action, as does sheathing it. While wielding this weapon, your speed is reduced to 5 and you suffer disadvantage on Dexterity saving throws._

**Overwhelm:** Costs 2 Points. \*When you miss an attack with this weapon by a margin less than or equal to the ability score modifier you used to attack with it, the force of your blow still rattles the enemy in their armor, dealing the base damage dice of the weapon but no other attack-based effects.

**Prowess:** Costs 2 Points. _Your attacks with this weapon suffer a -2 to attack and damage rolls, but you now add both your Strength and Dexterity modifiers to attack and damage rolls._

**Quickdraw:** Costs 1 Point, Requires Martial weapon. _While wielding this weapon, so long as you use it to attack on your first turn, you gain a +2 bonus to Initiative checks. This trait is stackable._

**Ranged (30/120):** Costs 3 Points. _You may attack targets within 120 feet of you with this weapon, although you suffer disadvantage on targets more than 30 feet away._

**Ranged (80/320):** Costs 4 Points. _You may attack targets within 320 feet of you with this weapon, although you suffer disadvantage on targets more than 80 feet away._

**Ranged (150/600):** Costs 5 Points. _You may attack targets within 600 feet of you with this weapon, although you suffer disadvantage on targets more than 150 feet away._

**Ranged (300/1200):** Costs 6 Points. Requires the **Oversize** trait. _You may attack targets within 1200 feet of you with this weapon, although you suffer disadvantage on targets more than 300 feet away._

**Reach (I):** Costs 2 Points. _When making a melee attack with this weapon, you may attack targets that are within 10 feet of you._

**Reach (II):** Costs 5 Points. _When making a melee attack with this weapon, you may attack targets that are within 15 feet of you._

**Thrown (20/60):** Costs 1 Point. _You may throw this weapon up to 60 feet, using the same ability modifiers you would use for a melee attack with it, but your thrown attacks beyond 20 feet suffer disadvantage._

**Thrown (40/120):** Costs 2 Points. _You may throw this weapon up to 120 feet, using the same ability modifier you would use for a melee attack with it, but your thrown attacks beyond 40 feet suffer disadvantage._

**Two-Handed:** Grants 2 Points. _You may only wield this weapon using both your hands. You may multiply your Strength modifier by 1.5, rounded up, for attack and damage rolls made with it._

**Unwieldy:** Grants 6 Points, Requires Not Ranged / Thrown. _Your attacks with this weapon against enemies within 5 feet of you are at disadvantage._

**Versatile:** Costs 0 Points. _You may wield this weapon in two hands, increasing its damage die by 1 step._

**Vicious:** Costs 2 Points. _Your critical hits with this weapon roll all the base damage die 1 additional time and add them to the damage._
