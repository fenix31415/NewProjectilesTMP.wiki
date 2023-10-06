In the FollowersData section, you can configure the parameters for the **Follower** _feature_. This feature allows the projectile to follow the caster. You can configure the target position and following mode.

## FollowersData

This is a map where keys are **strings** (starting with `key_`) and values are **instances of settings** for this feature. The key **identifies** the settings instance. In the [Triggers](Triggers) section, you can specify the instance of settings you need **using this key**.

An instance of settings is an **object** with the following fields.

* `origin`: a name of `node` of the origin. If empty, initial cast pos is used (default: "").
* `posOffset`: an offset of Spawn Group **center**, relative to origin (default: [0,0,0]).
* `shape` : a shape of the figure.
  * `Single`: just use origin as target point.
  * `Circle`: use one of spots on a circle.\
Set radius in `size` property and total projectiles count on the circle in `count` property.
* `normal`: a normal of **plane** of the figure (default: [0, 0, 1]).
* `xDepends`: determines whether the **vertical direction** of the initial rotation affects the resulting plane.
* `rounding`: should the projectile just **follow** the point or **fly around** it. Set radius in `roundingR` property.
* `instant`: determines whether the projectile is **glued** to target point or follows it (default: false).

## Example

```json
"FollowersData": {
    "key_follower_fire": {
      "center": "Point",
      "point": [0, 0, 70],
      "shape": "Single",
      "normal": [0, 0, 1],
      "xDepends": false,
      "rounding": true,
      "roundingR": 100
    }
  },
```