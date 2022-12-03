>>> **WARNING**: ERDB and the generated data has undergone a lot of structural changes and parts of this article are outdated. It can still be followed to grasp the concept but don't expect snippets to work as-is. The [script to calculate the AR](https://github.com/EldenRingDatabase/erdb/blob/master/src/erdb/utils/attack_power.py) is up to date though.

# Preamble

## What this article is for

This article goes though the process of calculating Elden Ring attack values using **ERDB data**. [ERDB](https://github.com/EldenRingDatabase/erdb) collects files extracted from the game and outputs JSONs with a **different** layout than original, modeled specifically to be easily parsable by whatever is reading them.

Because of this, the terminology is completely different than what is found in the game files ("scaling/strength field inside armaments.json" instead of "correctStrength field inside EquipParamWeapon"). Having said that, **I will try to use both terminologies whenever I can be concise about it, so this article can be followed in either case**.

## If you prefer to read code

I have written a reference attack power and status effect calculator in Python you can find [here](https://github.com/EldenRingDatabase/erdb/blob/master/src/erdb/utils/attack_power.py). It's commentated whenever new concepts are introduced so it should be easy to follow, but let me know otherwise. You can use it as reference to port the algorithm to your program and skip this article.

The script's API is used like this:
```python
from attack_power import Attributes, ArmamentCalculator, CalculatorData

attribs = Attributes.from_string("40,40,15,15,7")                # str, dex, int, fth, arc
data    = CalculatorData.create("/path/to/erdb_data")            # all data needed for calculations
calc    = ArmamentCalculator(data, "Claymore", "Heavy", "25")    # relevant data for weapon/affinity/level

attack_power = calc.attack_power(attribs)
phys = attack_power.physical                                     # can be accessed individually...
print(f"Physical: {phys.base} +{phys.scaling} ({phys.total})")

calc.set_affinity("Blood", data)                                 # relevant data gets re-cached

for effect, value in calc.status_effects(attribs).items():       # ... or can be accessed iteratively
    print(f"{effect}: {value.total}")
```

# Let's start

This article will in part be a documentation of the reference calculator mentioned above. I will write formulas as well as show relevant Pythonish pseudocode snippets related to them.

We will focus on calculating damages of every attack type and build up of every status effect, if the armament has any. Furthermore, every damage we calculate will be composed of two values: base damage and the added scaling. They are shown separate in-game, so let's have them split as well. The total AR will be the sum of base and added scaling values of every attack type.

# Requirements

### Data requirements

| required table | game counterpart | actual data needed |
| -------------- | ---------------- | ------------------ |
`armaments.json`<br/>/`Armaments` | `EquipParamWeapon` | <ul><li>requirements (per weapon)</li><li>base damage (per affinity)</li><li>base scaling (per affinity)</li><li>reinforcement type for `reinforcements.json` (per affinity)</li><li>IDs to `correction-graph.json` for each attack type/status effect (per affinity)</li><li>ID to `correction-attack.json` (per affinity)</li><li>[ERDB only] status effects (per affinity)</li><li>[Params only] status effect IDs to `SpEffectParam` (per affinity)</li><li>[ERDB only] upgraded value of a specific status effect (per level)</li></ul>
`reinforcements.json`<br/>/`Reinforcements` | `ReinforceParamWeapon` | <ul><li>damage multiplier (per level)</li><li>scaling multiplier (per level)</li><li>[Params only] `SpEffectParam` offset for status effect upgrade (per level)</li></ul>
`correction-graph.json`<br/>/`CorrectionGraph` | `CalcCorrectGraph` | <ul><li>scaling multiplier for an attack type per player attribute value (for each attribute)</li><li>scaling multiplier for a status effect per player arcane value (only for status effects that scale: poison, bleed, sleep, madness)</li></ul>
`correction-attack.json`<br/>/`CorrectionAttack` | `AttackElementCorrectParam` | <ul><li>"correction" boolean (ex. `isFaithCorrect_byFire`) specifying whether an attribute can scale an attack type (usually `true`)</li><li>"ratio" multiplier (ex. `InfluenceFaithCorrectRate_byFire`) specifying how impactful the scaling is (usually `1.0`)</li><li>"override" multiplier (ex. `overwriteFaithCorrectRate_byFire`) which overrides the base scaling of the armament (usually `-1` [Params], not defined [ERDB])</li></ul>

> **NOTE 1:** ERDB JSON files have an inner dict named after the file which contains the actual data (`armaments.json`/`Armaments`), snippets refer to this inner dict.

> **NOTE 2:** `SpEffectParam` is required for retrieving status effects if not using ERDB data.

> **NOTE 3:** `correction-attack.json`/`AttackElementCorrectParam` is not used for status effects.

> **NOTE 4:** `CalcCorrectGraph` defines different coefficients for how multipliers are calculated for player attribute value within certain thresholds. It is commonly converted to a form called `CalcCorrectGraphEz` where these coefficients and thresholds are turned into what resembles an actual graph, where every attribute value (from 0 to 150) is mapped to their respective multipliers. This way we don't need to do any calculations but only supply the attribute value to find the multiplier. `correction-graph.json` assumes the `CalcCorrectGraphEz` form. If you are curious about the conversion algorithm you can check it out in [Python](https://github.com/EldenRingDatabase/erdb/blob/077635b2707b5202e5c2b94fc984d8312a8ea1f9/scripts/generate_correction_graph.py#L7) or [C#](https://github.com/kingborehaha/CalcCorrectGraph-Calculation-Tool/blob/0f8d254c322eaeb9f091641920e2cb8faf6fa6d5/Form1.cs#L58).

### Input requirements (if using ERDB data)

* Armament name
* Armament affinity
* Armament upgrade level
* Player attributes affecting damage (strength, dexterity, intelligence, faith, arcane)

### Input requirements (if using extracted game data)

* Armament ID parsed into affinity-specific armament and upgrade level
* Player attributes affecting damage (strength, dexterity, intelligence, faith, arcane)

Having all that we can begin the calculations.

# Calculating Attack Power

## Attack Type

There are 5 attack types: physical, magic, fire, lightning, holy. Each of them will have a unique damage value for the given input. The total attack power is their sum, but we want to return every one of them separately.

**The formula is exactly the same for every attack type**. So, for the sake of clarity of the example, let's calculate only *fire* damage. Keep in mind that we want two values: base fire damage and the added fire damage from the upgrade level/attribute scaling.

## Base Fire Damage

To calculate the base fire damage we only multiply the fire damage of the weapon with the affinity applied with the multiplier we get from the upgrade level.

```blitzmax
' ERDB
affinity_properties      = Armaments/{armament_name}/affinity/{affinity}
reinforcement_type       = {affinity_properties}/reinforcement_type
reinforcement_properties = Reinforcements/{reinforcement_type}/{upgrade_level}

base_fire_damage = {affinity_properties}/damage/fire * {reinforcement_properties}/damage/fire

' game params
armament_properties      = EquipWeaponParam[{armament_id} + {affinity_id}]
reinforcement_type       = {armament_properties}/reinforceTypeId
reinforcement_properties = ReinforceWeaponParam[{reinforcement_type} + {upgrade_level}]

base_fire_damage = {armament_properties}/attackBaseFire * {reinforcement_properties}/fireAtkRate
```

## Scaled Fire Damage

Calculating the scaled fire damage requires some more work. First, this is where we take a look at every damage-affecting player attribute and its value. We need to calculate the scaled fire damage for **each** such attribute. **The actual scaled fire damage multiplier is the sum of all our results**.

**The formula is exactly the same for every damage-affecting player attribute**. So, again, for the sake of clarity of the example, let's calculate only scaled *fire* damage of the armament/affinity/level in relation to how much *faith* we have.

## Scaled Fire Damage (by Faith)

At this point we should know 3 important things: attack type is fire, attribute name is faith and its value is, say, 50 faith. Let's see how all of these are used here.

First of all, we take a look at `correction-attack.json`/`AttackElementCorrectParam` table. 1/3 of its properties are boolean which define whether fire damage should scale with faith at all (for this particular armament+affinity). If it's `false`, we just return `0.0` without doing anything.

```blitzmax
' ERDB
correction_attack_id = {affinity_properties}/correction_attack_id
if CorrectionAttack/{correction_attack_id}/correction/fire/faith == false:
    return 0.0

' game params
correction_attack_id = EquipWeaponParam[{armament_id} + {affinity_id}]/attackElementCorrectId
if AttackElementCorrectParam[{correction_attack_id}]/isFaithCorrect_byFire == 0:
    return 0.0
```

Another check we should do is for attribute requirements. But, before that, we need to grab something called scaling impact ratio (ERDB) or influence correct rate (Params). This multiplier (usually `1.0`) affects the end result but also the damage penalization when attributes are not met.

```blitzmax
' ERDB
scaling_impact_ratio = CorrectionAttack/{correction_attack_id}/ratio/fire/faith

' game params
scaling_impact_ratio = AttackElementCorrectParam[{correction_attack_id}]/InfluenceFaithCorrectRate_byFire
```

Now we check the requirements, and return penalized scaling if not met. This penalization is actually negative, so adding it to the base damage effectively lowers it. The formula goes like this (usually returns `-0.4`):

```blitzmax
if {faith_points} < Armaments/{armament_name}/requirement.get("faith", default=0):
    return 0.6 * ({scaling_impact_ratio} - 1) - 0.4

' use `properFaith` property from `EquipWeaponParam` for game params
```

There are no more checks after that, we're on our way to calculate the resulting fire/faith scaling.

Let's take a look at actual scalings, both ones in the weapon+affinity and multipliers we gain from the upgrade level. Remember `reinforcement_properties` we've defined a while back?

```blitzmax
base_scaling  = {affinity_properties}/scaling.get("faith", 0.0) ' correctFaith from EquipWeaponParam
level_scaling = {reinforcement_properties}/scaling/faith        ' correctFaithRate from ReinforceWeaponParam
```

But, base scaling can potentially be completely overridden. `correction-attack.json`/`AttackElementCorrectParam` is the one responsible, but thankfully it's the last time we need to look at it.

```blitzmax
' ERDB
base_scaling = CorrectionAttack/{correction_attack_id}/override/fire.get("faith", {base_scaling})

' game params
base_scaling = AttackElementCorrectParam[{correction_attack_id}]/overwriteFaithCorrectRate_byFire if not "-1"
```

Now, let's see how faith points come into play here. We calculate the value called scaling correction from them, utilizing `correction-graph.json`/`CalcCorrectGraphEz` (reminder that `CalcCorrectGraphEz` is the precalculated `CalcCorrectGraph` table).

```blitzmax
' ERDB
correction_id      = {affinity_properties}/correction_calc_id/fire
scaling_correction = CorrectionGraph/{correction_id}/{faith_points}

' game params
correction_id      = {affinity_properties}/correctType_Fire
scaling_correction = CalcCorrectGraphEz[{correction_id}]/{faith_points}
```

And with that, we have all the values needed to know the faith scaling for fire damage on a particular armament+affinity:

```blitzmax
return {scaling_impact_ratio} - 1 + {base_scaling} * {level_scaling} * {scaling_correction} * {scaling_impact_ratio}
```

## Resulting Fire Damage

Now, we need to calculate this scaled value for every player attribute and sum everything up. After summing, multiply it with base fire damage we calculated in the previous section to get the effective damage boost from the attributes.

```blitzmax
fire_scaling_multiplier = fire_scaling("strength") + fire_scaling("dexterity") + ... ' int, fth, arc
' scaled_fire_damage    = {base_fire_damage} * {fire_scaling_multiplier} <- NOT YET RIGHT
```

One last thing we need to keep in mind: the game introduces a lower cap on `scaled_fire_damage` in case multiple `fire_scaling`s are negative values (because multiple requirements might not be met). This cap is the lowest `fire_scaling` for all attributes we calculated and it simply means that `fire_scaling_multiplier` cannot go lower than it.

```blitzmax
fire_scaling_low_cap = min(fire_scaling("strength"), fire_scaling("dexterity"), ...)
scaled_fire_damage   = {base_fire_damage} * max({fire_scaling_low_cap}, {fire_scaling_multiplier})

return {base_fire_damage}, {scaled_fire_damage} ' return the two values from our function
```

# Calculating Status Effects