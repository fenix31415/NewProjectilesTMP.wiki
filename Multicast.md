This feature will allow you to launch **multiple projectiles**. All projectiles is divided by _Spawn Group_. All projectiles of the same group of the same type make up some kind of figure, and the same settings of the initial position, initial angle, spread, etc. also apply to them.

Multicast itself is a **set of _Spawn Groups_**, for each of which a basic type of projectile is defined, as well as new types, if necessary.

## MulticastSpawnGroups

This is a **map** in which **keys are strings** (starting with `key_`) and values are _spawn groups_ objects. The keys are unique, you will use them in _Multicast Data_ to refer to the _Spawn Group_ you need. **Values are objects**, that describe a position, shape, rotations, etc. of the Spawn Group.

When creating a projectile, its type, initial position and initial direction are **known**. These are the original values for _Spawn Group_. To **create** the _Spawn Group_ content, the following steps occur:
1. The _initial parameters_ are **determined**.\
The _center_ of the _Spawn Group_ is the initial position of the projectile, the _parallel direction_ of the _Spawn Group_ is the initial direction of the projectile.
2. The _Spawn Group_ _center_ is **shifted** by the specified offset.
3. The plane in which the projectiles will be placed is determined: this is the plane with the calculated _center_ and the **specified normal**.\
The normal is **relative** to the _parallel direction_.
4. Projectiles are placed according to the **figure** in the resulting **plane**, as well as figure rotation.
5. The **initial direction** of the projectiles is determined.
6. The **positions** of the projectiles change by a **random** amount.
7. An **offset is added** to each **direction**.
8. Each **direction** changes by a **random** amount.

You can **control** these steps using the settings. Don't worry, it's really hard to understand the first time. Programming is even harder. I advise you to **just experiment**. Start with the minimum number of settings. Change something, look at the result. Add settings **one by one** and you will understand what each of them does. Do not forget to **refer to the described algorithm** to make it easier to understand the settings.

_Spawn Group_ has following fields.
* `count`: **number of projectiles** in the _Spawn Group_ (default: 1).
* `origin`: a name of `node` of the origin. If empty, initial cast pos is used (default: ""). See 2.
* `posOffset`: an offset of Spawn Group **center**, relative to origin (default: [0,0,0]). See 2.
* `normal`: a normal of resulting **plane** of _Spawn Group_ (default: [0,1,0], i.e. forward). See 3.
* `xDepends`: determines whether the **vertical direction** of the _Spawn Group_ affects the resulting plane.
* `shape`: a [method](Multicast#spawn-group-shape) of **placing** projectiles **in a plane**. See 4. 
* `planeRotate`: an angle to **rotate** a figure (default: 0). See 4.
* `rotation`: a [method](Multicast#spawn-group-rotation) to **determine** _initial direction_ of placed projectiles. See 5. This parameter can take these values.
* `posRnd`: the maximum value of the **random** projectile **position offset** for each axis (default: [0,0,0]). See 6.
* `rotOffset`: a value that **added to** every calculated projectile **rotation** (default: [0,0,0]). See 7.
* `rotRnd`: the maximum value of the **random** projectile **rotation offset** for each axis (default: [0,0]). See 8.
* `sound`: a method of **playing sound** in _Spawn Group_. This parameter can take these values.
  * `Single` (default): play sound **once** for the _Spawn Group_.
  * `Every`: play sound for **every** projectile in the _Spawn Group_.
  * `None`: **do not play** sounds for the _Spawn Group_.

### Spawn Group Shape

After determining the Spawn Group plane, the projectiles are placed. This can be done in different ways.

* `Single` (default): place the projectiles in the **center** of the _Spawn Group_.
* `HorizontalLine`: place projectiles in **horizontal line**.
* `VerticalLine`: place projectiles in **vertical line**.
* `Circle`: **arrange** projectiles in a **circle**.
* `HalfCircle`: **arrange** projectiles in a **half** of a circle.
* `FillSquare`: place projectiles **inside a square**.
* `FillCircle`: place projectiles **inside a circle**.
* `Sphere`: **arrange** projectiles by **sphere**.

### Spawn Group Rotation

In different situations, it may be necessary to orient the projectiles differently. The direction may depend on the direction of the _Spawn Group_, on the position of the projectile and the center of the _Spawn Group_, on the target of the attacker, and so on. The following options are currently available.

* `Parallel` (default): set **same** direction, as _Spawn Group_'s direction.
* `ToSight`: projectiles aimed **to** caster's **target**.
* `ToCenter`: projectiles are aimed **at the center** of the _Spawn Group_.
* `FromCenter`: projectiles are aimed **from the center** of the _Spawn Group_.


## MulticastData

This is a map where keys are strings (starting with `key_`) and values are instances of settings for this feature. The key **identifies** the settings instance. In the [Triggers](riggers) section, you can specify the instance of settings you need **using this key**. An instance of settings is an **array** of objects (single _Spawn Data_ may consists of several _Spawn Groups_) with the following fields.

* `spawn_group`: a **key** of the _Spawn Group_ from [MulticastSpawnGroups](Multicast#multicastspawngroups).
* `TriggerFunctions` (optional): [functions](Triggers#triggerfunctions) to call on every created projectile.

### Weapon or Spell

To cast a projectile, you need to know whether it is an **arrow or a magic** projectile. To do this, there are fields `weapID`, `arrowID`, `spellID`. It can contains _FormID_, as well as value `"Current"`, which means "use initial spell/arrow of the _Spawn Group_". Only one of the `weapID` or `spellID` should be defined. **Make sure** that if you use `"Current"` for `spellID`, then _Spawn Group_ has initial **spell** (i.e. it is triggered by spell casted). Same for `weapID`. `arrowID` is **optional**, default is `"Current"`.

### Homing + Multicast

It is possible to set targets for projectiles **evenly** among the detected targets. If field `Homing` is defined inside `TriggerFunctions`, the object can contain field `HomingDetection`. It defines the method of setting targets.

* `Individual` (default): Find the target for each projectile **independently**. Often they will fly into the same enemy.
* `Evenly`: first get all possible targets for the entire _Spawn Group_, and then aim each projectile **at random one** of them.

## Example

```json
"MulticastSpawnGroups": {
  "key_shape": {
    "count": 20,
    "shape": "FillCircle",
    "rotRnd": [1,1],
    "size": 200,
    "posOffset": [0, 0, 200]
  }
},

"MulticastData": {
  "key_multicast_1": [
    {
      "weapID": "Current",
      "spawn_group": "key_shape",
      "NewProjsType": {
        "Homing": "key_speed_4",
        "homing_detection": "Evenly"
      }
    }
  ]
}
```
