Every time a new projectile appears in the game, it passes the **triggers conditions test**. If the trigger passes the test, it **changes the type** of projectile according to the **data** in `TriggerFunctions`. If several triggers pass the test, then they are all **executed**, but the result depends on the feature used. For example, if two triggers use the Homing feature, then the result of the latter is applied. If both triggers use the Multicast feature, then both are triggered.

## Triggers

It is an **array** of objects with the following fields:

* `conditions`: an object of [conditions](Triggers#trigger-conditions) that the trigger **must satisfy**.
* `TriggerFunctions`: [information](Triggers#triggerfunctions) about **used features** in this trigger and their setting instances.
* `disableOrigin`: whether to cast the triggered projectile or not (default: false).

## Trigger conditions

Every key-value pair represents a condition. Key is a name of the condition, value -- the value that is needed to the condition.
Functions can be one of the following:

* `Hand`: compare `value` with the **casting source**. One of the following: `Both`, `Left`, `Right`.
* `BaseIsFormID`: compare `value` with the projectile's **base** FormID.
* `EffectHasKwd`: check if the projectile's spell has an **effect** with keyword with FormID = `value`.
* `SpellHasKwd`: check if the projectile's **spell** has keyword with FormID = `value`.
* `CasterIsFormID`: compare `value` with the projectile **caster** FormID.
* `CasterBaseIsFormID`: compare `value` with the projectile **caster's base** FormID.
* `CasterHasKwd`: check if the caster has **keyword** (either on base or in active effects) with FormID = `value`.
* `WeaponBaseIsFormID`: compare `value` with the bow's FormID.
* `WeaponHasKwd`: check if the bow has **keyword** with FormID = `value`.

Also it is possible to run triggers as **event callbacks**. In `conditions` object add boolean _key_(s) with **event**(s) **name**(s). This trigger runs only when one of the events occurs. Events can be one of the following:
* `Swing`: triggers when an actor get _weaponSwing_ **anim event**.
* `HitMelee`: triggers when an actor **hits someone**.
* `HitProjectile`: triggers when an actor hits someone with projectile.
* `Cast`: triggers when an actor casts a spell.
* `EffectStart`: triggers when an actor get applied an effect.


## TriggerFunctions

Here you specify what should change in the projectile if the trigger conditions are passed.\
This is an object whose **keys** are the **name** of the feature, and the **values** is **key** from the list of data instances of this object.\
Use `HomingRotate` to just set initial direction to desired target and `Homing` to make projectile homing.\
The value can also have the value `"Disable"`. In this case, the corresponding feature will be disabled when the trigger is called.

There are also two other functions. They can change a variable using the specified number. They can add, multiply and set the value. Use `value` field to set it.

* `Speed`: alter speed of the projectile.
* `Range`: alter range of the projectile.

## Example

```json
"Triggers": [
  {
    "conditions": {
      "Hand": "Both",
      "BaseIsFormID": "0x7"
    },
    "TriggerFunctions": {
      "Multicast": "key_MC_fireball"
    },
    "disableOrigin": true
  }
]
```