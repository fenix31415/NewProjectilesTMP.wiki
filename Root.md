Each new _feature_ in the mod allows you to change some parameters of the projectile. By changing these parameters, you can create **many new types** of projectiles. For example, the `Homing` feature allows not only to enable the homing of the projectile, but also to change its maximum **rotation speed** during homing. This means that you can create projectiles that slowly change their trajectory, as well as ultra-precise projectiles that always hit the target.

To do this, you need to create several **instances** of parameters for each _feature_ and distribute them to the projectiles you need using the [Triggers](Triggers). Each feature is configured in a **separate section** where you can specify **key-value pairs** for each **parameter instance**.

## Triggers

In the "[Triggers](triggers)" section, you can specify the **conditions** under which the projectile released by the game should change its type, as well as which **parameters instance** to choose. To specify this, use the **key** from the settings of the **corresponding feature**. You can use many _features_ at single projectile at once.

Available features:
* [Homing](Homing) -- make projectile homing.
* [Multicast](Multicast) -- launch many projectiles at once.
* [Followers](Followers) -- make projectile follow the caster
* [Emitters](Emitters) -- call some function every some period of time during the flight.

## HomingData

In the "[HomingData](Homing#homingdata)" section, you can configure the parameters for the `Homing` _feature_.

## MulticastSpawnGroups

In the "[MulticastSpawnGroups](Multicast#multicastspawngroups)" section, you can configure the _Spawn Groups_ for the [MulticastData](Multicast#multicastdata).

## MulticastData

In the "[MulticastData](Multicast#multicastdata)" section, you can configure the parameters for the `Multicast` _feature_.

## EmittersData

In the "[EmittersData](Emitters#emittersdata)" section, you can configure the parameters for the `Emitters` _feature_.

## FollowersData

In the "[FollowersData](Followers#followersdata)" section, you can configure the parameters for the `Follower` _feature_.

## FormIDs

You will often work with FormIDs when using this mod. To read about the format and how to simplify this work, refer to the "[FormIDs](FormIDs)" section.

## Example

```json
{
  "FormIDs": { },

  "HomingData": { },

  "MulticastSpawnGroups": { },
  "MulticastData": { },

  "Triggers": [ ]
}
```