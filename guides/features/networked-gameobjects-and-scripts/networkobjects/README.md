---
description: >-
  Details on the different types of NetworkObjects that will be referenced
  throughout the guides.
---

# NetworkObjects

## NetworkObject

Any GameObject with a [**NetworkObject**](../../../../fishnet-building-blocks/components/network-object.md) component on it will be considered a "NetworkObject" in these guides going forward.\
\
Review the [**NetworkObject**](../../../../fishnet-building-blocks/components/network-object.md) component Page for details on the various settings for a **NetworkObject.**

When you are to add a [**NetworkBehaviour**](../../../../fishnet-building-blocks/components/network-behaviour-components/README.md) component to your prefabs or scene objects the NetworkBehaviour will search for a NetworkObject component on the same object, or within parent objects. If a NetworkObject is not found then one will be added automatically to the top-most object.

## Spawned NetworkObject

NetworkObjects that are Instantiated and Spawned using ther ServerManager.Spawn() method will be considered a "Spawned NetworkObject".\
\
"IsSpawned" Property will be marked True internally on the NetworkObject Component.

## Scene NetworkObject

Any **NetworkObject** that exists as part of the Scene aka - never instantiated/spawned into the scene, will be considered a "**Scene NetworkObject**" in these guides going forward.\
\
"IsSceneObject" property will be marked true on the attached [**NetworkObject**](../../networked-gameobjects-and-scripts/networkobjects/README.md/) component internally.

## Global NetworkObject

Any **NetworkObject** with their bool "IsGlobal" marked "true" either in the inspector or with code will be considered a "**GlobalNetworkObject**" in the guides going forward.

**GlobalNetworkObjects** will automatically be put into the ("DontDestroyOnLoad") scene when instantiated on the server, and when spawned on the clients.

{% hint style="info" %}
Scene objects cannot be marked as global. All global objects must be instantiated and spawned.
{% endhint %}

## Nested NetworkObject

Any [**NetworkObject**](../../networked-gameobjects-and-scripts/networkobjects/README.md) that are a child of another **NetworkObject** will considered a "**Nested NetworkObject**" in these guides going forward.\
\
"IsNested" property will be marked true on the attached **NetworkObject** component internally.

## Parenting NetworkObjects at runtime

To make a spawned **NetworkObject** a child of another at runtime, use `SetParent` on the **NetworkObject** instead of Unity's `transform.SetParent`. To remove it from its parent, use `UnsetParent`.

```csharp
// Attach the sword to the player's hand.
swordNob.SetParent(handNetworkBehaviour);

// Or use a NetworkObject. Its first NetworkBehaviour becomes the parent.
swordNob.SetParent(playerNob);

// Detach the sword again.
swordNob.UnsetParent();
```

Some rules apply:

* The new parent must have a **NetworkBehaviour** on the same GameObject. If you want to parent to a GameObject which has no scripts of its own, such as a hand bone, add an **EmptyNetworkBehaviour** component to it.
* The object being parented must also have at least one **NetworkBehaviour**.
* Nested NetworkObjects which were spawned as part of a prefab cannot change their parent. Nested scene NetworkObjects can.
* Parenting changes the object's observers to match its new root, so the object will be visible to the same clients as its new parent.

`SetParent` only changes the parent locally. To have the change sent to other clients, add a [NetworkTransform](../../../../fishnet-building-blocks/components/network-transform.md) to the object with **Synchronize Parents** enabled, and call `SetParent` on the side which has authority over the NetworkTransform: the server, or the owner when the NetworkTransform is client authoritative. Clients which join later will receive the current parent when the object is spawned for them.

{% hint style="warning" %}
If the parent is changed with `transform.SetParent` instead, the NetworkTransform will log a warning, and the parent will not be tracked correctly by FishNet.
{% endhint %}
