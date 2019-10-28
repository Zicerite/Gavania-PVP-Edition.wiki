**WIP Page.**

**Important Note:** Internal tier is based on the internal numbering thing java uses, so technically speaking, HP Regen 1 is internally HP Regen 0.

# HP Regen:
Formula: HP Healed = (0.2%Max*(Internal_Tier+1) + (1.5+(Internal_Tier*1.5))) **Every 0.4 seconds.**
Examples: HP Regen 2 heals 0.5% Max HP, plus a flat of 4 HP.

* HP Regen 1: 0.2% + 1.5
* HP Regen 2: 0.4% + 3.0
* HP Regen 3: 0.6% + 4.5
* HP Regen 4: 0.8% + 6.0
* HP Regen 5: 1.0% + 7.5
* HP Regen 6: 1.2% + 9.0
* HP Regen 7: 1.4% + 10.5
* HP Regen 8: 1.6% + 12.0
* HP Regen 9: 1.8% + 13.5
* HP Regen 10+: 2.0% + 15.0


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
Formula: Cooldown = (0.4*(Internal_Tier+0.4)) Seconds, **Every 1 second.**

* Haste 1: 0.4 second reduction
* Haste 2: 0.8 second reduction
* Haste 3: 1.2 second reduction
* Haste 4: 1.6 second reduction
* Haste 5: 2.0 second reduction
* Haste 6: 2.4 second reduction
* Haste 7: 2.8 second reduction
* Haste 8: 3.2 second reduction
* Haste 9: 3.6 second reduction
* Haste 10+: 4.0 second reduction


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
Formula: Stamina Healed = (Internal_Tier+1) **Every 0.4 seconds.**

* Speed 1: 1 Stamina every 0.4 Seconds
* Speed 2: 2 Stamina every 0.4 Seconds
* Speed 3+: 3 Stamina every 0.4 Seconds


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