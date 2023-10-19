Every time a new projectile appears in the game, it is checked against the **triggers conditions**. If the trigger passed the test, it **modifies** the projectile parameters, **changes** the projectile type, **call** function according to the **data** in `TriggerFunctions`.

If several triggers pass the test, then their functions are all **applys**, but the result depends on the feature used. For example, if two triggers use the Homing feature, then the result of the latter is applies. If both triggers use the Multicast feature, then both MultiCasts happens.

## Triggers

The `Triggers` section is an **array** of objects with the following fields:

* The `conditions` field is an object of [conditions](Triggers#trigger-conditions) that the trigger **must satisfy**.
* The `TriggerFunctions` field is an object of used [features](Triggers#triggerfunctions) in this trigger, as well as their setting instances.
* The `disableOrigin` field is a boolean value that determines whether to cast the triggered projectile or not (default: false).

## conditions

Every key-value pair represents a condition. Key is a name of the condition, value -- the value that is needed to the condition.
The condition functions can be one of the following:

* `Hand`: compare `value` with the **casting source**. One of the following: `Both`, `Left`, `Right`.
* `ProjBaseIsFormID`: compare `value` with the projectile's **base** FormID.
* `EffectHasKwd`: check if the projectile's spell has an **effect** with keyword with FormID = `value`.
* `EffectIsFormID`: compare `value` with the effect FormID.
* `SpellHasKwd`: check if the projectile's **spell** has keyword with FormID = `value`.
* `SpellIsFormID`: compare `value` with the spell FormID.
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

In the `TriggerFunctions` section, specify the functions that are called in this trigger. This is a json-object. In the `disableOrigin` field, specify whether to cancel the launch of the projectile (for `ProjAppeared' condition) (default: false). The `functions` field is an array of objects, each of which describes a trigger function.

### functions

In the `type` field, specify the type of function to be called. It can be one of:

* `SetRotation`: Aim the projectile at the target.\
   In the `id' field, specify [HomingData](Homing#homingdata) instance key.
* `SetHoming`: Make the projectile homing.\
   In the `id` field, specify [HomingData](Homing#homingdata) instance key or `Disable` to disable the function.
* `SetEmitter`: Make a projectile Emitter.\
   In the `id` field, specify [EmitterData](Emitters#emittersdata) instance key or `Disable` to disable the function.
* `SetFollower`: Make a projectile Follower.\
   In the `id` field, specify [FollowerData](Followers#followersdata) instance key or `Disable` to disable the function.
* `ApplyMultiCast`: Perform MultiCast.\
   In the `id` field, specify [MulticastData](Multicast#multicastdata) instance key.
* `ChangeSpeed`: Change the projectile speed.\
   The function allows you to change the speed value. In the `type` field, specify the type of change (`Set`, `Add`, `Mul`), in the `value` field, specify the value to change.
* `ChangeRange`: Change the Range of the projectile. Same as for `ChangeSpeed`.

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