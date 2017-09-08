Skills are special abilities that each player can upgrade as they level up. Unlike powers/spells, each player can use any skills, but only if they are upgraded to their first level or more. For example, a skill that has never been upgraded cannot be used.

That is when skill points are useful because they allow players to upgrade their skills.
Skills are also highly customizable.

## Configuration ([skills.yml](https://github.com/mofortin/LowbrainCore/blob/master/resources/skills.yml))



## Current list of implemented skills:
### spread
When shooting with your bow, will spread arrows (in arc). Depending on the level of the skill, more arrows will be shot. For example, at level one, one more arrow will be shot and so on. For this particular skill, you can customize the angle at which each additional arrow is shot.
### barrage
When shooting with your bow, will shoot additional arrows in the same direction as the first one shot. It produces a kind of burst. Depending on the level of the skill, more arrows will be shot. One additional arrow per level.
### burst
Exactly like barrage but currently disabled in the config file due to server tick issue. Burst is faster then barrage.
### sniper
When shooting with your bow, will increase the speed of the arrow and remove the effect of gravity. So it basically shoots a straight arrow until it hits something.
### flaming_arrow
If your arrow shot from your bow hits an entity (player or mob), it sets it on fire using fire_tick
### poison_arrow
If your arrow shot from your bow hits an entity (player or mob), it poisons it using poison potion effect
### frozen_arrow
If your arrow shot from your bow hits an entity (player or mob), it freezes it using slow potion effect
### fire_slash
When hitting an entity (player or mob) with a hand weapon, it sets it on fire using fire_tick
### poison_slash
When hitting an entity (player or mob) with a hand weapon, it poisons it using poison potion effect
### frozen_slash
When hitting an entity (player or mob) with a hand weapon, it freezes it using slow potion effect
### power_hit
When hitting an entity (player or mob) with a hand weapon, it add additional damage and knock back the entity in the opposite direction.
### absorb
When hitting an entity (player or mob) with ether a hand weapon or with an arrow, it absorbs damage done as health.
### lightning_strike
When hitting an entity (player or mob) with a hand weapon, it performs a lightning strike right above it causing additional damage and fire damage.
### lightning_bolt
When hitting an entity (player or mob) with an arrow, it performs a lightning strike right above it causing additional damage and fire damage.


