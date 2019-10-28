**WIP Page.**

**Important Note:** Internal tier is based on the internal numbering thing java uses, so technically speaking, HP Regen 1 is internally HP Regen 0.

# HP Regen:
Formula: HP Healed = (0.6%Max + (1+(Internal_Tier*2))) **Every 0.25 seconds.**

* HP Regen 1: 0.6% + 1
* * Assuming 1000 HP: 28/s
* HP Regen 2: 0.6% + 3
* * Assuming 1000 HP: 36/s
* HP Regen 3: 0.6% + 5
* * Assuming 1000 HP: 44/s
* HP Regen 4: 0.6% + 7
* * Assuming 1000 HP: 52/s
* HP Regen 5: 0.6% + 9
* * Assuming 1000 HP: 60/s
* HP Regen 6: 0.6% + 11
* * Assuming 1000 HP: 68/s
* HP Regen 7: 0.6% + 13
* * Assuming 1000 HP: 76/s
* HP Regen 8: 0.6% + 15
* * Assuming 1000 HP: 84/s
* HP Regen 9: 0.6% + 17
* * Assuming 1000 HP: 92/s
* HP Regen 10+: 0.6% + 19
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


# Wither: (Will change next patch)
Damage Formula = TBA **Every 1.5 seconds.**

* Wither 1+: 1% Percent HP, 10 Flat Damage, 15 Stamina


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


# Ignition:
Damage: 3% Max HP, + 5 Flat Damage **Every 1 second.**

Note 1: Having Fire Resistance makes you immune to the damage, and cleanses it immediately.

Note 2: Phoenix takes 50% less damage from this effect.

Note 2: Falk is immune to this effect.