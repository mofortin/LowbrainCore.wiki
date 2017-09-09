Skills are special abilities that each player can upgrade as they level up. Unlike powers/spells, each player can use any skills, but only if they are upgraded to their first level or more. For example, a skill that has never been upgraded cannot be used.

That is when skill points are useful because they allow players to upgrade their skills.
Skills are also highly customizable.

**Useful commands:**
- /lbcore setskill <name> : to set the current skill
- /lbcore skills : to list all skills and their current level
- /lbcore upskill <name> : to upgrade a skill to his next level
- /lbcore getskill : get current skill
- /lbcore skill <name> : get the skill description
- /lbcore myskill <name> : get the skill info (+level)

Take note that skills are executed while pressing the shift key.

***

## Configuration ([skills.yml](https://github.com/mofortin/LowbrainCore/blob/master/resources/skills.yml))

### operations:
For each skills, you can specify which type of operation will be used when calculating ether, cooldown (cooldown_operation), skillpoints requirement (skillspoints_operation), mana cost (mana_cost_operation) and requirements (requirements_operation). Here is the list of type of operations that can be use.

* **0: additive** : base + (value * level-1), ex : level 1 = 20, level 2 = 20 + ( 5 * (2-1) ) = 25, level 3 = 20 + ( 5 * (3-1) ) = 30. so it add 5 at each level (you can use negatives)
* **1: multiplicative** : base * value ^ level-1, ex : level 1 = 20, level 2 = 20 * 1.5 ^ 2-1 = 30, level 3 = 45 (to reduce you can use value < 0, for exemple 0.75)
* **2: multiplicative** : base + ( (base*value) * level-1), ex: level 1 = 20, level 2 = 40, level 3 = 60

### Event type (event_type):
Skills can be ether executed when performing an attack with a one handed weapon (sword, axe, etc), with a bow or with both

* **bow_shoot** : skill will on be usable while shooting with a bow
* **attack_entity** : skill will on be usable while attacking an entity with a handed weapon
* **both** : skill can be executed on both situation

### Effects:
You can apply more then one effect on each skill. You just need to list them. Here is a list of available effect and their purpose.
* **fire_tick :** apply fire tick damage upon hit
* **freeze :** apply slowness effect upon hit
* **poison :** apply poison effect upon hit
* **lightning :** spawn a lightning strike on target (sets it on fire)
* **absorb :** absorb damaged done as health
* **damage :** do additional damage
* **knockback :** knocks the target backward
* **gravity (bow_shoot only) :** disable arrow gravity (straight arrow)
* **speed (bow_shoot only) :** increase the velocity of the arrow

Effect value have different behavior for certain kind of effects

- for effects **fire_tick**, **poison** and **freeze**, the value indicates the duration in seconds @ level 1
- for **damage**, the value indicates the additional damage done @ level 1
- for **absorb**, it indicates the percentage (0.1 = 10%) absorbed as health @ level 1
- for **knockback**, it indicates the power at which the target will be knockback @ level 1
- for **gravity**, 1 = on, 0 = false
- for **lightning**, the value is not use
- for **speed**, it indicates the multiplier used on the arrow velocity @ level 1

You can also use a template for each value such as min, max and function_type (well see bellow)

### Effects function type (effects_function_type):
- **function_type 0 = lineare** : a x + b
- **function_type 1 = cubique** : a x^2 + b ==> difference between level 1 and 2 is lower then level 99 and 100
- **function_type 2 = square** : a x^0.5 + b ==> difference between level 1 and 2 is higher then level 99 and 100

When using a template (min, max, function_type) instead of a single value on effects, function_type determines the way the generated value will be calculated.

### Additional configurations variables:
- **max_level** : max level at which the skill is upgradable
- **base_skillpoints_cost** : number of skillpoints required to upgrade skill (from level 0 to level 1)
- **base_mana_cost** : mana required to execute skill (@ level 1)
- **base_cooldown** : time between each attack (in seconds) (@ level 1)
- **base_requirements** : look [@ items requirements](https://github.com/mofortin/LowbrainCore/wiki/Item-requirements) (without race and class)

For additional informations and default skill templates and example, you can look at [skills.yml](https://github.com/mofortin/LowbrainCore/blob/master/resources/skills.yml).

***

## Current list of implemented skills:
* **spread** : When shooting with your bow, will spread arrows (in arc). Depending on the level of the skill, more arrows will be shot. For example, at level one, one more arrow will be shot and so on. For this particular skill, you can customize the angle at which each additional arrow is shot.
* **barrage** : When shooting with your bow, will shoot additional arrows in the same direction as the first one shot. It produces a kind of burst. Depending on the level of the skill, more arrows will be shot. One additional arrow per level.
* **burst** : Exactly like barrage but currently disabled in the config file due to server tick issue. Burst is faster then barrage.
* **sniper** : When shooting with your bow, will increase the speed of the arrow and remove the effect of gravity. So it basically shoots a straight arrow until it hits something.
* **flaming_arrow** : If your arrow shot from your bow hits an entity (player or mob), it sets it on fire using fire_tick
* **poison_arrow** : If your arrow shot from your bow hits an entity (player or mob), it poisons it using poison potion effect
* **frozen_arrow** : If your arrow shot from your bow hits an entity (player or mob), it freezes it using slow potion effect
* **fire_slash** : When hitting an entity (player or mob) with a hand weapon, it sets it on fire using fire_tick
* **poison_slash** : When hitting an entity (player or mob) with a hand weapon, it poisons it using poison potion effect
* **frozen_slash** : When hitting an entity (player or mob) with a hand weapon, it freezes it using slow potion effect
* **power_hit** : When hitting an entity (player or mob) with a hand weapon, it add additional damage and knock back the entity in the opposite direction.
* **absorb** : When hitting an entity (player or mob) with ether a hand weapon or with an arrow, it absorbs damage done as health.
* **lightning_strike** : When hitting an entity (player or mob) with a hand weapon, it performs a lightning strike right above it causing additional damage and fire damage.
* **lightning_bolt** : When hitting an entity (player or mob) with an arrow, it performs a lightning strike right above it causing additional damage and fire damage.


