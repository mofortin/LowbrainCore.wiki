# Parameters
## Global information (read first)
maximum : the best value possible<br/>
minimum : the worst value possible<br/>
variables : the amounts by wich the specific attribute is multiplied by to calculate the x value<br/>
range : creates a range and get a random number in that range<br/>

function: you can use your own string function if you want to. If a function is defines it will automatically be used<br/>
instead of variables<br/>
function format goes like this : 0.5 * {0} + 0.5 * {1} + 10, strength, dexterity<br/>

### exemple:
```yaml
  by_projectile:
    enable: true
    function:
    variables:
      strength: 0.333
      dexterity: 0.666
    maximum: 2
    minimum: 0.5
    range: 0.015
```
Now lets explain the example.

Lets say our player is Level 75 with 45 strength and 80 dexterity. The default damage done by a bow is about 11.<br/>
The formula will look like this : <br/>
Using function_type 1 (cubic) and with a max stats to 100
- a (slope) =  (maximum - minimum) / (max_stats)^2 = (2 - 0.5) / 100^2 = 0.00015
- x (variables) = 0.333 * strength + 0.666 * dexterity = 0.333 * 45 + 0.666 * 80 = 68.265
- b (origin) = minimum = 0.5
- result = a * x^2 + b = 1.199 <== this is our multiplier.

Then, we take that result and generate an random value between (result - 0.015 , result + 0.015).
Let say we got 1.15 as a final multiplier. Now the the damage will be 11 * 1.15 = 12.65

If there is no range (or zero). the damage is just multiplied directly

### function types:
- function_type **0** = linear : a x + b
- function_type **1** = cubic : a x^2 + b ==> difference between level 1 and 2 is lower then level 99 and 100
- function_type **2** = square : a x^0.5 + b ==> difference between level 1 and 2 is higher then level 99 and 100

### Range types:
- range_type **0** = randomize multiplier
- range_type **1** = randomize value (after multiplier is applied)

***

## Now the good stuff
```yaml
# for information on function type look at the top of the page
# this defines the global function type used. but can be overriding  for each
# specific multiplier bellow
function_type: 1

# level multiplier. next level = (current level * multiplier) + current level
next_lvl_multiplier: 1.1

# multiplier by which natural occurring experience(mob kill, mining, farming, etc) is multiply
# So, whenever a player gains experience from those natural sources, the amount will be multiplied
# by the value bellow (default to 1)
natural_xp_gain_multiplier: 1.0

# define player courage statistics
courage:
 # enable or disable this functionality
 enable: true
 # initial value for each player
 initial: 0
 # define gain of courage for each type of mobs... Default for default value
 on_mob_kills:
  default: 2
  # bat: 1
  # wither: 10
 # define gain of courage on death
 on_death: -2
 on_player_kill: # currently not customizable

# define player reputation statistics
reputation:
 # enable or disable this functionality
 enable: true
 # initial value for each player
 initial: 0
 # define gain of reputation for each type of mobs... Default for default value
 on_mob_kills:
  default: 1
  # bat: 1
  # wither: 10
 # define gain of reputation on death
 on_death: -1
 on_player_kill: # currently not customizable
 # define status based on reputation
 # you can implement infinite numbers of status, you just need to list them as follow
 # each status as an interval ('from' to 'to), use -inf for -negative infinite and +inf for positive infinite
 # reputation status can be used for item requirements
 status:
  civil:
   from: -10
   to: 10
  savior:
   from: 11
   to: +inf
  deamon:
   from: -11
   to: -inf

# when player kills another player
# caught with EntityDeathEvent when both damager and damagee are players
on_player_kills_player:
 # disabling this functionality will remove any experience gained when a player kills another player
 enable: true
 # this initial amount of experience gained on kill. it is use as a base
 base_exp: 25
 # multiplier by which base exp is multiplied by level
 killer_level_gain_multiplier: 0.5
 # multiplier by which base exp is multiply by level difference between players (low lvl player kill high lvl player = higher exp gain and vice-versa)
 level_difference_multiplier: 0.5
 # with theses parameters, a low level player killing a high level player will gain much more experience then the way arround

# when a player attack another entity (mobs or player, it doesn't mather)
# caught by EntityAttackEntityEvent when the damager is a player
on_player_attack_entity:

 # enable critical hit
 # allows player to randomly do critical hit (increasing the damage)
 critical_hit:
  enable: true
  # the chance percentage to do a critical hit
  chance:
   maximum: 0.15
   minimum: 0
   range: 0
   variables:
    agility: 0.25
    intelligence: 0.5
    dexterity: 0.25
  # the multiplier apply to the damage when a player succeed a critical hit
  damage_multiplier:
   maximum: 1.75
   minimum: 1.25
   range: 0.05
   variables:
    agility: 0.25
    intelligence: 0.25
    dexterity: 0.5

 # enable player to have a chance to apply magic(potion) effect
 # you will be able to define what are the magic effects in the section bellow
 chance_of_creating_magic_attack:
  maximum: 0.5
  minimum: 0.0
  variables:
   intelligence: 1.0

 # in case of magic attack succeeded, create the potion effect
 # to better understand effect level, look for the minecraft potion effect wiki on internet
 creating_magic_attack:
  enable: true
  # the duration of the effect (in seconds)
  duration:
   maximum: 10.0
   minimum: 0.05
   variables:
    intelligence: 0.75
    dexterity: 0.25

  # you can specify for each type of effect, the maximum and minimum level, and the variables
  # for more information on status (potion) effects : https://minecraft.gamepedia.com/Status_effect
  # if  succeeded, the effect will be directly applied to the entity being hit.
  harm:
   enable: true
   maximum: 3
   minimum: 0
   variables:
    intelligence: 1.0
  # maximum and minimum have no effect on blindness
  blindness:
   enable: true
   maximum: 4
   minimum: 0
   variables:
    intelligence: 1.0
  # maximum and minimum have no effect on confusion
  confusion:
   enable: true
   maximum: 4
   minimum: 0
   variables:
    intelligence: 1.0
  slow:
   enable: true
   maximum: 5
   minimum: 0
   variables:
    intelligence: 1.0
  poison:
   enable: true
   maximum: 4
   minimum: 0
   variables:
    intelligence: 1.0
  weakness:
   enable: true
   maximum: 5
   minimum: 0
   variables:
    intelligence: 1.0
  wither:
   enable: true
   maximum: 5
   minimum: 0
   variables:
    intelligence: 1.0

 # bellow are the damage multiplers for different types of attack
 # the damage will be applied to the current event damage.
 # like so : event.setDamage(event.getDamage * multiplier);

 # when a player attack an entity with a weapon (sword, axe, any other type of handheld item)
 by_weapon:
  enable: true
  maximum: 2.5
  minimum: 0.05
  range: 0.015
  variables:
   strength: 1.0

 # when a player attack an entity with a magic item (potion, flame, etc)
 # when using LowbrainItem, attack with a staff will be considered as magic.
 by_magic:
  enable: true
  maximum: 2.5
  minimum: 0.05
  range: 0.015
  variables:
   intelligence: 0.85
   dexterity: 0.15

 # when a player attack an entity with a projectile (mainly arrows)
 by_projectile:
  enable: true
  maximum: 1.5
  minimum: 0.05
  range: 0.015
  variables:
   strength: 0.34
   dexterity: 0.66

 # enable missing attack. the values are the amount of chance a player can miss an attack
 # when the entity is an other player, it will be merge with the chance to dodge an attack of the other player
 chance_of_missing:
  enable: true
  maximum: 0.01
  minimum: 0.15
  variables:
   agility: 1

 # enable backstab damage multiplier
 # allows player to do additional damage when hitting an entity from behind 
 # by default backstab multiply damage by 1.15 but you can still modify it
 backstab:
  enable: true
  maximum: 1.15
  minimum: 1.15
  range: 0
  variables:

# when a player gets damaged (any source)
# caught by both EntityDamageEvent and EntityAttackEntityEvent 
on_player_get_damaged:
 # you can specify the damage multipliers for each source of damage
 # you can specify a default. if the default is enabled, it will be used whenever the source is not defined or not found bellow
 # if you delete a section (source) it will do the same as disabelling it
 # here is the list of all possible cause
 # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html
 by_magic:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   intelligence: 0.15
   magic_resistance: 0.85

 by_poison:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   intelligence: 0.15
   magic_resistance: 0.85

 by_wither:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   intelligence: 0.15
   magic_resistance: 0.85

 by_void:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   defence: 1.0

 by_fire:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   defence: 0.25
   magic_resistance: 0.6
   intelligence: 0.15

 by_lava:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   defence: 0.25
   magic_resistance: 0.6
   intelligence: 0.15

 by_lightning:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   defence: 0.25
   magic_resistance: 0.6
   intelligence: 0.15

 by_hot_floor:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   defence: 0.4
   magic_resistance: 0.45
   intelligence: 0.15

 by_fire_tick:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   defence: 0.25
   magic_resistance: 0.6
   intelligence: 0.15

 by_explosion:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 0.85
   strength: 0.15

 by_fall:
  enable: true
  maximum: 0.5
  minimum: 1.0
  variables:
   defence: 0.25
   agility: 0.75

 by_fly_into_wall:
  enable: true
  maximum: 0.5
  minimum: 1.0
  variables:
   defence: 0.75
   agility: 0.25

 by_contact:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 1.0

 by_arrow:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 1.0

 by_projectile:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 1.0

 by_weapon:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 1.0

 by_suffocation:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 0.15
   agility: 0.15
   intelligence: 0.70

 by_starvation:
  enable: true
  maximum: 0.333
  minimum: 1.0
  variables:
   defence: 0.15
   agility: 0.15
   intelligence: 0.70

 by_drowning:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 0.15
   agility: 0.15
   intelligence: 0.70

 # set a default values
 by_default:
  enable: true
  maximum: 0.3333
  minimum: 1.0
  variables:
   defence: 1.0

 # when a player get it, it has the possibility to reduce bad potion effect
 # it wont reduce the level but the duration
 reducing_bad_potion_effect:
  enable: true
  maximum: 0.333
  minimum: 1.0
  range: 0.15
  variables:
   magic_resistance: 0.75
   intelligence: 0.25

 # it also has the chance to remove completitly the effects
 chance_of_removing_magic_effect:
  enable: true
  maximum: 0.5
  minimum: 0.0
  variables:
   magic_resistance: 0.70
   intelligence: 0.2
   dexterity: 0.1

 # the chance to dodge an attack
 # allows player to randomly dodge attacks 
 chance_of_dodging:
  enable: true
  maximum: 0.15
  minimum: 0.01
  variables:
   agility: 1

# when a player shoots with a bow
# caught by EntityShootBowEvent when the shooter is a player
on_player_shoot_bow:
 enable: true
 # precision will affect arrow vector(direction) on both x and y axes
 # a perfect precision will be 1 since the vector direction will not be affected by the multiplier
 precision:
  minimum: 0.5
  maximum: 1
  variables:
   dexterity: 1
  range: 0.015
 # the speed will affect the arrow vector velocity
 # higher multiplier means higher velocity. this can cause small visual glitch,
 # when shooting the arrow may look like its going in the wrong direction but is actually going in the right one.
 # Still, when the arrow finally hit something, it will be in the right spot
 speed:
  maximum: 2.0
  minimum: 0.5
  variables:
   strength: 0.666
   dexterity: 0.333
  range: 0.05

# when a player consume a potion
# allows player to increase their potion effect on consomption depending on their stats
# will affect potion duration and level on consomption
on_player_consume_potion:
 enable: true
 range: 0.1
 maximum: 2.0
 minimum: 1.0
 variables:
  intelligence: 1.0

# when a player dies
on_player_dies:
 enable: true
 # percentage of experience a player lose on death
 # this does not affect minecraft in-game experience but only the player's plugin experience.
 xp_loss: 15

 # item drop will affect the amount of dropped item
 # minimum value of 1 means a player will lose 100% of his inventory
 # maximum value of 0.1 means a player will only lose 10% of his inventory
 items_drops:
  enable: true
  maximum: 0.1
  minimum: 1
  variables:
   intelligence: 0.85
   agility: 0.15

# generic player attributes
# google minecraft generic attributes for more informations
# or visit : https://minecraft.gamepedia.com/Attribute
player_attributes:
 # affects player movement speed
 movement_speed:
  enable: true
  maximum: 0.3
  minimum: 0.2
  variables:
   agility: 1.0

 # affects player attack speed (the little bar appearing on screen while attacking)
 attack_speed:
  enable: true
  maximum: 7
  minimum: 3
  variables:
   agility: 0.85
   dexterity: 0.15
 
 # this is actually not a real minecraft attribute
 # it affects the total mana a player has
 total_mana:
  enable: true
  # max and min for mana isn't use, (use race base and max mana instead)
  maximum: 50
  minimum: 10
  variables:
   intelligence: 1.0
 
 total_health:
  enable: true
  # max and min for health isn't use, (use race base and max health instead)
  maximum: 50
  minimum: 10
  variables:
   vitality: 1.0
 
 # affects the quantity of regen mana per regeneration tick
 mana_regen:
  enable: true
  maximum: 2.5
  minimum: 0.0
  variables:
   intelligence: 1.0

 luck:
  enable: true
  maximum: 512
  minimum: 0
  variables:
   intelligence: 0.85
   agility: 0.15

 knockback_resistance:
  enable: true
  maximum: 0.99
  minimum: 0.0
  variables:
   strength: 0.5
   defence: 0.5
```