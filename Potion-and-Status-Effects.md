**WIP Page.**

**Important Note:** Internal tier is based on the internal numbering thing java uses, so technically speaking, HP Regen 1 is internally HP Regen 0.

# HP Regen:
Formula: HP Healed = (0.6%Max + (1+(Internal_Tier*2))) **Every 0.25 seconds.**

* HP Regen 1: 0.6% + 1
* * Assuming 500 HP: 16/s
* * Assuming 750 HP: 22/s
* * Assuming 1000 HP: 28/s
* HP Regen 2: 0.6% + 3
* * Assuming 500 HP: 24/s
* * Assuming 750 HP: 30/s
* * Assuming 1000 HP: 36/s
* HP Regen 3: 0.6% + 5
* * Assuming 500 HP: 32/s
* * Assuming 750 HP: 38/s
* * Assuming 1000 HP: 44/s
* HP Regen 4: 0.6% + 7
* * Assuming 500 HP: 40/s
* * Assuming 750 HP: 46/s
* * Assuming 1000 HP: 52/s
* HP Regen 5: 0.6% + 9
* * Assuming 500 HP: 48/s
* * Assuming 750 HP: 54/s
* * Assuming 1000 HP: 60/s
* HP Regen 6: 0.6% + 11
* * Assuming 500 HP: 56/s
* * Assuming 750 HP: 62/s
* * Assuming 1000 HP: 68/s
* HP Regen 7: 0.6% + 13
* * Assuming 500 HP: 64/s
* * Assuming 750 HP: 70/s
* * Assuming 1000 HP: 76/s
* HP Regen 8: 0.6% + 15
* * Assuming 500 HP: 72/s
* * Assuming 750 HP: 78/s
* * Assuming 1000 HP: 84/s
* HP Regen 9: 0.6% + 17
* * Assuming 500 HP: 80/s
* * Assuming 750 HP: 86/s
* * Assuming 1000 HP: 92/s
* HP Regen 10+: 0.6% + 19
* * Assuming 500 HP: 88/s
* * Assuming 750 HP: 94/s
* * Assuming 1000 HP: 100/s


# Mana Regen:
Formula: Mana Healed = (4+(Internal_Tier*3)) **Every 0.25 seconds.**

* Mana Regen 1: 4 (16/s)
* Mana Regen 2: 7 (28/s)
* Mana Regen 3: 10 (40/s)
* Mana Regen 4: 13 (52/s)
* Mana Regen 5: 16 (64/s)
* Mana Regen 6: 19 (76/s)
* Mana Regen 7: 22 (88/s)
* Mana Regen 8: 25 (100/s)
* Mana Regen 9: 28 (112/s)
* Mana Regen 10+: 31 (124/s)


# Mana Degen:
Formula: Mana Drained = (4+(Internal_Tier*3))-1 **Every 0.25 seconds.**

* Mana Regen 1: -4 (-16/s)
* Mana Regen 2: -7 (-28/s)
* Mana Regen 3: -10 (-40/s)
* Mana Regen 4: -13 (-52/s)
* Mana Regen 5: -16 (-64/s)
* Mana Regen 6: -19 (-76/s)
* Mana Regen 7: -22 (-88/s)
* Mana Regen 8: -25 (-100/s)
* Mana Regen 9: -28 (-112/s)
* Mana Regen 10+: -31 (-124/s)


# Haste:
Formula: Cooldown = (0.1+(Internal_Tier*0.05)) Seconds, **Every 0.25 seconds.**

* Haste 1: 0.1 second reduction (0.4/s)
* Haste 2: 0.15 second reduction (0.6/s)
* Haste 3: 0.2 second reduction (0.8/s)
* Haste 4: 0.25 second reduction (1/s)
* Haste 5: 0.3 second reduction (1.2/s)
* Haste 6: 0.35 second reduction (1.4/s)
* Haste 7: 0.4 second reduction (1.6/s)
* Haste 8: 0.45 second reduction (1.8/s)
* Haste 9: 0.5 second reduction (2/s)
* Haste 10+: 0.55 second reduction (2.2/s)


# Poison:
Damage Formula:
* Percent of Missing HP Damage = ((Internal_Tier + 5) + (Internal_Tier * Internal_Tier)) **Every 1.25 seconds**
* Flat Damage = ((Internal_Tier + 5) * 1.5)

Mana Damage Formula:
* Mana Damage = (-1 * ((Internal_Tier * 10) + 20)) **Every 1.25 seconds**


Note 1: Missing Health refers to the difference between their current, and max HP, meaning Poison deals more damage the less HP the afflicted has.

Note 2: Poison doesn't do anything when below 10% HP.

Note 3: Reaper's "Decay Shield" passive does not reduce mana damage.

Note 4: Poison prevents Natural HP and Mana Regeneration.

* Poison 1: 5% Missing Damage, 7.5 Flat Damage, -20 Mana Damage
* Poison 2: 7% Missing Damage, 9 Flat Damage, -30 Mana Damage
* Poison 3: 11% Missing Damage, 10.5 Flat Damage, -40 Mana Damage
* Poison 4: 17% Missing Damage, 12 Flat Damage, -50 Mana Damage
* Poison 5+: 25% Missing Damage, 13.5 Flat Damage, -60 Mana Damage


# Wither:
Percent Damage Formula = (0.5+(Internal_Tier*0.25)) **Every 1 second.**

Flat HP Damage Formula = (4+(Internal_Tier*2))

Stamina Damage Formula = (8+(Internal_Tier*1))

* Wither 1: 0.5% Percent HP, 4 Flat Damage, 8 Stamina
* Wither 2: 0.75% Percent HP, 6 Flat Damage, 9 Stamina
* Wither 3: 1% Percent HP, 8 Flat Damage, 10 Stamina
* Wither 4: 1.25% Percent HP, 10 Flat Damage, 11 Stamina
* Wither 5: 1.5% Percent HP, 12 Flat Damage, 12 Stamina
* Wither 6: 1.75% Percent HP, 4 Flat Damage, 13 Stamina
* Wither 7+: 2% Percent HP, 16 Flat Damage, 14 Stamina


# Speed:
Formula: Stamina Healed = (Internal_Tier+1) **Every 0.333 seconds.**

* Speed 1: 1 Stamina (3.333/s)
* Speed 2: 2 Stamina (6.666/s)
* Speed 3: 3 Stamina (9.999/s)
* Speed 4: 4 Stamina (13.332/s)
* Speed 5+: 5 Stamina (16.335/s)


# Slowness:
* Disables Natural Stamina Regeneration.


# Fatigue:
* Disables Left and Right click skills.


# Invisibility:
Random chance of Dodging the damage of an attack.

Formula: ((Internal_Tier + 1) * 0.1)% Chance

* Invisibility 1: 10% Chance
* Invisibility 2: 20% Chance
* Invisibility 3: 30% Chance
* etc


# Fire Resistance:
Makes you immune to all Fire Damage, and Fire type environmental effects.

Note 1: Falk passively has Fire Resistance, thus making him immune to all fire type effects at all times.


# Ignition:
Damage: 3% Max HP, + 5 Flat Damage **Every 1 second.**

Note 1: Having Fire Resistance makes you immune to this effect.

Note 2: Phoenix takes 50% less damage from this effect.


# Hot Floor (Magma Block):
Damage: 6% Max HP, + 6 Flat Damage **Every 0.5 seconds.**

Note 1: Having Fire Resistance makes you immune to this effect.


# Lava:
Damage: 8% Max HP, + 6 Flat Damage **Every 0.5 seconds.**

Note 1: Having Fire Resistance makes you immune to this effect.

Note 2: Lava causes a lingering Ignition effect, the longer you are in the lava. (This is a Minecraft thing that can't be changed.)


# Contact (Cactus):
Damage: 2% Max HP, + 2 Flat Damage **Every 0.5 seconds.**

Note 1: This is currently unused, as there is no Cactus blocks in any of the maps.


# Magic (Instant Damage Potions):
Damage: 8% Max HP, + 5 Flat Damage

Note 1: This is currently unused, as there is no Witches being used on the server at all.


# Disarm:
Blocks Physical Attacks from triggering.

Note 1: Technically unused by itself, but is active with Silence to create the Hitstun effect.


# Silence:
Blocks Skill Attacks from triggering.

Note 1: Technically unused by itself, but is active with Disarm to create the Hitstun effect.


# Hitstun:
Blocks All Attacks from triggering. This is a combination of Disarm and Silence. You can still move around though.

Note 1: Due to a chat problem, the chat will say that you are "Silenced" rather than in Hitstun.


# Cursed:
Prevents, and instantly purges, all positive effects on the afflicted.


# Rooted:
Prevents vertical and horizontal movement on the afflicted.


# Stun:
Tries to prevent the movement of afflicted enemies, and prevents the casting of all skills.


# Invincible:
Prevents regular damage being taken on the afflicted.

Note 1: Piercing damage goes through this.


# Hitstun Immunity Armor (HIA):
Prevents Hitstun from being inflicted on the afflicted.


# Demonic Bleeding:
Causes a 60% Healing debuff.
Deals 10 Stamina Damage per second.
Causes a 15% Damage and Defense debuff.

For Shadow-Barbarians exclusively:
Damaging a target with the Demonic
Bleed status effect, drains 50 Mana,
8 Stamina, and heals 75% of the
dealt damage. Shadow-Barbarians
can not be inflicted with this status
effect. This status effect can not be
cleansed. Only players are affected by this.


# Death:
Instant Cooldown Reduction: 10% Current, then +8 more seconds reduced.

Note 1: This effects all skills.