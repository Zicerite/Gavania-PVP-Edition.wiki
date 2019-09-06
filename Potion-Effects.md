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
Formula: Mana Healed = (0.1%Max*(Internal_Tier+1) + (1.5+(Internal_Tier*1.5))) **Every 0.4 seconds.**

* Mana Regen 1: 0.1% + 1.5
* Mana Regen 2: 0.2% + 3.0
* Mana Regen 3: 0.3% + 4.5
* Mana Regen 4: 0.4% + 6.0
* Mana Regen 5: 0.5% + 7.5
* Mana Regen 6: 0.6% + 9.0
* Mana Regen 7: 0.7% + 10.5
* Mana Regen 8: 0.8% + 12.0
* Mana Regen 9: 0.9% + 13.5
* Mana Regen 10+: 1.0% + 15.0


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


# Speed:
Formula: Stamina Healed = (Internal_Tier+1) **Every 0.4 seconds.**

* Speed 1: 1 Stamina every 0.4 Seconds
* Speed 2: 2 Stamina every 0.4 Seconds
* Speed 3+: 3 Stamina every 0.4 Seconds


# Poison:
Damage Formula: 6% of Missing Health, + 4 Flat Damage. ** Every Poison Tick **

Mana Damage Formula: -40 ** Every Poison Tick **


Note 1: Missing Health refers to the difference between their current, and max HP, meaning Poison deals more damage the less HP the afflicted has.


Note 2: Poison deals damage every time a Poison tick occurs. The delay between each Tick is dependent on the Poison Tier.


Note 3: Poison only deals 1 Damage when below 10% HP, and does not deal Mana Damage when below 10% HP.


Note 4: Poison's Mana Damage is always -40, even if you are playing the Reaper class.


* Poison 1+ Tick: Every 1.25 Seconds