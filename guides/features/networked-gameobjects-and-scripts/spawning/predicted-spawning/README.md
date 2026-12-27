---
description: >-
  Predicted spawning an object allows a client to spawn an object locally and
  begin using networked features immediately, including RPCs.
---

# Predicted Spawning

{% hint style="warning" %}
Currently predicted spawns cannot be nested during the spawning process. We are looking to remove this limitation throughout the development of version 4.
{% endhint %}

Normally only the server may spawn networked objects. If a client wants something spawned, such as a projectile, it asks the server and waits a full round trip before the object appears. Predicted spawning removes that wait: the client spawns the object itself, sees it straight away, and the server checks the request and spawns it for everyone else.

The term predicted spawning also means predicted despawning, where the client may despawn the object locally while awaiting for a server response.

## The short version

With predicted spawning set up, **you spawn on the client exactly as you would on the server**. Call `Spawn` on the client. You do not need a ServerRpc.

## A simple example

In this example the local player presses Space to spawn a ball in front of them.

{% stepper %}
{% step %}
### Enable predicted spawning on the ServerManager

Select the [ServerManager](../../../../../fishnet-building-blocks/components/managers/server-manager.md) on your NetworkManager object and check **Allow Predicted Spawning**. It is off by default. If your NetworkManager has no ServerManager yet, add one.
{% endstep %}

{% step %}
### Set up the ball prefab

Make a ball prefab with a NetworkObject, and add the [PredictedSpawn](../../../../../fishnet-building-blocks/components/prediction/predictedspawn.md) component to it. Leave **Allow Spawning** and **Allow Despawning** checked.

Make sure the prefab is in your spawnable prefabs, like any other prefab you spawn over the network.
{% endstep %}

{% step %}
### Spawn the ball from the client

Add this script to your player prefab and assign the ball prefab.

{% code title="BallSpawner.cs" lineNumbers="true" %}
```csharp
using FishNet.Object;
using UnityEngine;

public class BallSpawner : NetworkBehaviour
{
    [SerializeField]
    private NetworkObject _ballPrefab;

    private void Update()
    {
        // Only the local player spawns balls.
        if (!IsOwner)
            return;

        if (Input.GetKeyDown(KeyCode.Space))
            SpawnBall();
    }

    private void SpawnBall()
    {
        Vector3 position = transform.position + transform.forward;
        NetworkObject ball = Instantiate(_ballPrefab, position, transform.rotation);
        // Same call the server would make. Pass Owner so this client owns the ball.
        Spawn(ball, Owner);
    }
}
```
{% endcode %}
{% endstep %}
{% endstepper %}

That is all. The same script works on a host, where the call is a normal server spawn.

## What happens when the client calls Spawn

1. The ball spawns on the calling client right away, using an ObjectId the server reserved for that client. Its `OnStartClient` runs immediately, and because `Owner` was passed, `IsOwner` is already true.
2. The client sends the spawn to the server.
3. The server checks that the object allows predicted spawning. If it does, the ball spawns on the server, `OnStartServer` runs, and the server spawns it for the other clients.
4. If the server rejects the spawn, the calling client destroys its copy.

To predicted despawn, call `Despawn` on the object from the client, again as you would on the server.

## Common mistakes

* **Spawning inside a ServerRpc.** That is a normal server spawn and the client still waits a round trip. Call `Spawn` directly on the client.
* **Spawning the prefab instead of an instance.** Instantiate the prefab first, then spawn the instance.
* **Not passing an owner.** Without an owner the client does not own the object, so ownership checks such as `IsOwner` and ServerRpcs which require ownership will not work for it.
* **Getting kicked.** The server kicks a client which predicted spawns an object without a PredictedSpawn component, with **Allow Spawning** off, or with nested NetworkObjects. The client logs an error and does not send the spawn in these cases, so a kick usually means the client and server settings differ.
* **Spawning too quickly.** Each client has a limited number of reserved ObjectIds, set by **Reserved Object Ids** on the ServerManager. If they run out before the server sends more, the spawn fails with an error.

## Controlling who may spawn

Out of the box, any client may predicted spawn and despawn an object with a PredictedSpawn component. To add your own rules, such as rate limits or only letting a client despawn objects it spawned, inherit from PredictedSpawn and override its methods. See [Custom Predicted Spawning](custom-predicted-spawning.md) for a walkthrough.

You can also send extra data with the spawn using [spawn payloads](../spawn-payloads.md).
