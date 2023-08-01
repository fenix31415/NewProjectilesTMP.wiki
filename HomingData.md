In the HomingData section, you can configure the parameters for the **Homing** _feature_. This feature allows the projectile to become homing. You can adjust the trajectory, the intensity of rotation and the method of capturing the target.

## HomingData

This is a map where keys are **strings** (starting with `key_`) and values are **instances of settings** for this feature. The key **identifies** the settings instance. In the [Triggers](Triggers) section, you can specify the instance of settings you need **using this key**.

An instance of settings is an **object** with the following fields.

* `type`: trajectory selection. There are several types of trajectories:
  *  `ConstSpeed`: The projectile has a **constant linear velocity**, but a **limited angular velocity** of rotation.\
     In the `rotationTime` field, specify the time it takes for the projectile to **turn 180 degrees**.\
     The **smaller** the value, the more accurate the projectile. Reasonable values: **2.5-5**.
  * `ConstAccel`: The projectile has a **limited acceleration**. In the `acceleration` field, specify **its value**.\
     The **higher** the value, the more accurate the projectile. Reasonable values: **5-50**.
* `target` (optional): the **method** of capturing the target. The following values are available:
  * Nearest: The projectile selects the **nearest** NPC.
  * Hostile (default): The projectile selects the **nearest hostile** NPC.
  * Cursor: The projectile selects the NPC **closest to the cursor** in the specified radius.\
    Specify the radius in the `cursorAngle` field in **degrees**. Reasonable values: 5-15, maximum value: 90.

## Example

```json
"HomingData": {
    "key_speed_slow": {
      "type": "ConstAccel",
      "acceleration": 5,
      "target": "Hostile"
    },
    "key_speed_fast": {
      "type": "ConstSpeed",
      "rotationTime": 2,
      "target": "Cursor",
      "cursorAngle": 10
    }
  }
```