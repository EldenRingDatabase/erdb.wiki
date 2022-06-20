# Preamble

## What this article is for (pls read)

This article goes though the process of calculating Elden Ring attack values using **ERDB data**. [ERDB](https://github.com/EldenRingDatabase/erdb) collects files extracted from the game and outputs JSONs with a **different** layout than original, modeled specifically to be easily parsable by whatever is reading them.

Because of this, the terminology is completely different than what is found in the game files ("scaling/strength field inside armaments.json" instead of "correctStrength field inside EquipParamWeapon"). Having said that, **I will try to use both terminologies whenever I can be concise about it, so this article can be followed in either case**.

## If you prefer to read code

I have written a reference attack power and status effect calculator in Python you can find here [here](https://github.com/EldenRingDatabase/erdb/blob/master/scripts/attack_power.py). It's commentated whenever new concepts are introduced so it should be easy to follow, let me know otherwise. You can use it as a reference to port the algorithm to your program and skip this article.

The script provides API used like this:
```python
from attack_power import Attributes, ArmamentCalculator, CalculatorData

player_attribs = Attributes.from_string("40,40,15,15,7")                   # strength, dexterity, intelligence, faith, arcane
calc_data      = CalculatorData.create(pathlib.Path("/path/to/erdb_data")) # object storing all data needed for calculations
armament_calc  = ArmamentCalculator(calc_data, "Claymore", "Heavy", "25")  # object caching relevant data for weapon/affinity/level

attack_power = armament_calc.attack_power(player_attribs)
physical     = attack_power.physical                                       # can be accessed individually...
print(f"Physical: {physical.base} +{physical.scaling} ({physical.total})")

armament_calc.set_affinity("Blood", calc_data)                             # change some property, relevant data gets re-cached

for effect, value in armament_calc.status_effects(player_attribs).items(): # ... or can be accessed while iterating
    print(f"{effect}: {value.base} +{value.scaling} ({value.total})")
```