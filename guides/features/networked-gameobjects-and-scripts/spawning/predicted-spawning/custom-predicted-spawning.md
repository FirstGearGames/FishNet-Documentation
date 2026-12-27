---
description: >-
  A tutorial for customizing who may predicted spawn and despawn an object, and
  validating those requests on the server, by inheriting PredictedSpawn.
---

# Custom Predicted Spawning

Predicted spawning lets a client spawn an object locally and use it right away, without waiting for the server to answer. This is useful when waiting a full round trip would feel bad, such as a client firing a projectile or placing a building. The server still has the final say, and in this tutorial you will use that to decide who may spawn and despawn an object.

To learn how predicted spawning works in general, see the [predicted spawning guide](README.md).

## Prerequisites

{% stepper %}
{% step %}
### Enable predicted spawning on the ServerManager

Select your [ServerManager](../../../../../fishnet-building-blocks/components/managers/server-manager.md) and check **Allow Predicted Spawning**. If a client sends a predicted spawn while this is disabled, the server kicks that client.

**Reserved Object Ids** controls how many ObjectIds are reserved for each client's predicted spawns. Raise it if clients need to spawn many objects before the server responds.
{% endstep %}

{% step %}
### Add the prefab to your spawnable prefabs

The prefab you want to predicted spawn must be a NetworkObject within your spawnable prefabs, like any other prefab you spawn over the network.
{% endstep %}

{% step %}
### Use a PredictedSpawn component on the prefab

The prefab needs a [PredictedSpawn](../../../../../fishnet-building-blocks/components/prediction/predictedspawn.md) component, or a component which inherits from it. Next you will create that component.
{% endstep %}
{% endstepper %}

## Writing the custom component

`PredictedSpawn` exposes four virtual methods you can override. Each returns true to allow the action.

| Method | Runs on | When |
| --- | --- | --- |
| `OnTrySpawnClient` | Client | Before the client predicted spawns. |
| `OnTrySpawnServer` | Server | When a client's predicted spawn arrives. |
| `OnTryDespawnClient` | Client | Before the client predicted despawns. |
| `OnTryDespawnServer` | Server | When a client's predicted despawn arrives. |

By default they return the **Allow Spawning** and **Allow Despawning** settings on the component. The server checks those settings before calling your override, and kicks the client if they are off, so your server overrides only run when the setting is already on. `OnTrySpawnClient` is currently called without an owner, so its `owner` parameter is always null.

We will make a `ProjectilePredictedSpawn` which:

* Limits how often each connection may spawn.
* Only lets a connection spawn if it owns at least one object, such as its player.
* Only lets a connection despawn projectiles it spawned itself.

{% code title="ProjectilePredictedSpawn.cs" lineNumbers="true" %}
```csharp
using System.Collections.Generic;
using FishNet.Component.Ownership;
using FishNet.Connection;
using UnityEngine;

public class ProjectilePredictedSpawn : PredictedSpawn
{
    /// <summary>
    /// Minimum seconds between predicted spawns for a single connection.
    /// </summary>
    private const float MIN_SPAWN_INTERVAL = 0.25f;

    /// <summary>
    /// Time of the last accepted spawn for each connection, by ClientId. Server only.
    /// Static because each spawned projectile is a new instance of this component.
    /// </summary>
    private static readonly Dictionary<int, float> _lastSpawnTimes = new();

    public override bool OnTrySpawnServer(NetworkConnection spawner, NetworkConnection owner = null)
    {
        // Only connections which own at least one object may spawn.
        if (spawner.FirstObject == null)
            return false;

        // A client may only spawn objects owned by itself, or by nobody.
        // An unowned spawn arrives as an invalid connection, not null.
        if (owner.IsValid && owner != spawner)
            return false;

        // Rate limit.
        float now = Time.time;
        if (_lastSpawnTimes.TryGetValue(spawner.ClientId, out float lastTime) && now - lastTime < MIN_SPAWN_INTERVAL)
            return false;

        _lastSpawnTimes[spawner.ClientId] = now;
        return true;
    }

    public override bool OnTryDespawnServer(NetworkConnection despawner)
    {
        // Only the connection which predicted spawned this object may despawn it.
        return NetworkObject.PredictedSpawner == despawner;
    }
}
```
{% endcode %}

Replace the `PredictedSpawn` component on your projectile prefab with `ProjectilePredictedSpawn`, and make sure **Allow Spawning** and **Allow Despawning** are checked.

{% hint style="info" %}
The client methods run only on the client, so a modified client can skip them. Use them to save bandwidth and give quick feedback, but always put real validation in the server methods.
{% endhint %}

{% hint style="warning" %}
The static dictionary grows with each connection that spawns. In a real project remove entries when connections disconnect, for example through `ServerManager.OnRemoteConnectionState`.
{% endhint %}

## Spawning from the client

On the client, instantiate the prefab and call Spawn on the instance, exactly as you would on the server. FishNet detects that the server is not running and sends a predicted spawn instead. This example reads input through the legacy Input Manager; use your own input code if your project only has the Input System enabled.

{% code title="ProjectileShooter.cs" lineNumbers="true" %}
```csharp
using FishNet.Object;
using UnityEngine;

public class ProjectileShooter : NetworkBehaviour
{
    [SerializeField]
    private NetworkObject _projectilePrefab;

    [SerializeField]
    private Transform _muzzle;

    private void Update()
    {
        if (!IsOwner)
            return;

        if (Input.GetKeyDown(KeyCode.Space))
            Fire();
    }

    private void Fire()
    {
        NetworkObject projectile = Instantiate(_projectilePrefab, _muzzle.position, _muzzle.rotation);
        // Pass the owner you want the object to have. Here it is the local client.
        Spawn(projectile, Owner);
    }
}
```
{% endcode %}

To predicted despawn, call `Despawn` on the object from the client as you would on the server.

## What happens on rejection

If the server rejects a predicted spawn because a check returned false, it sends a failed response and the client destroys the object it spawned locally. Your code should expect that anything it did with the object in the meantime may disappear.

A predicted despawn is different. The client despawns the object locally right away, and if the server rejects it the request is ignored. No response is sent to the client, so the object stays alive on the server and other clients while it is gone for the client which tried to despawn it.

If a client runs out of reserved ObjectIds, the spawn fails on the client with an error and nothing is sent. Increase **Reserved Object Ids** or spawn less often.

## Tips

* Keep `OnTrySpawnClient` and `OnTryDespawnClient` consistent with the server checks, so well behaved clients are rarely rejected.
* Predicted spawns sent while the feature is disabled, or for objects which do not allow it, are treated as exploit attempts and the client is kicked. Return false from your overrides for requests which are merely not allowed.
* Leave **Allow Spawning** and **Allow Despawning** on and put runtime conditions, such as the player being dead, in your overrides. Turning a setting off with `SetAllowSpawning` or `SetAllowDespawning` makes the server kick any client whose request arrives afterwards, and for spawning the setting is read from the newly instantiated object, so changing it on an existing instance has no effect.
* Predicted spawning cannot currently be nested, and prefabs containing nested NetworkObjects are not supported.
* You can send extra data with the spawn using [spawn payloads](../spawn-payloads.md).
