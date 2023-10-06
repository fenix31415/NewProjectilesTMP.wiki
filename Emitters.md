It is possible to **call a function** every time interval. At the moment, you can change the projectile speed, as well as call all the functions from the [Triggers](Triggers) section. You cannot perform two functions at different time intervals. At the moment, each projectile can perform one function once in a specified amount of time.

## EmittersData

This is a map where keys are **strings** (starting with `key_`) and values are **instances of settings** for this feature. The key **identifies** the settings instance. In the [Triggers](Triggers) section, you can specify the instance of settings you need **using this key**.

An instance of settings is an **object** with the following fields.

* `interval`: function call interval.
* `type`: a [function](Emitters#emitter-type) to call.
* `limited`: does **number of calls** is limited (default: false). If true, use following keys to configure:
  * `count`: a number of calls (default: 1).
  * `destroyAfter`: whether to **destroy** the projectile **after** the last call (default: false).


### Emitter Type

In this field, you can specify the type of function you want to perform on projectile. The field has the following values.

* `NewProjType`: the function calls **triggers**. In field `NewProjsType` you can set them.
* `AccelerateToMaxSpeed`: the function **accelerates** projectile from current to max speed.\
   In field `time` you can set the **time to accelerate** from the current speed to the max speed.

## Example

```json
"EmittersData": {
  "key_emitter_1": {
    "interval": 0.2,
    "type": "NewProjType",
    "NewProjsType": {
      "Multicast": "key_spawn_fireball"
    },
    "destroyAfter": true
  }
}
```
