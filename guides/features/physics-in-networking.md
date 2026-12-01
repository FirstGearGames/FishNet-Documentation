---
description: >-
  The three main ways to network physics objects with FishNet, client
  authoritative, server authoritative, and client-side prediction, and how to
  choose between them.
---

# Physics in Networking

Physics is one of the harder things to network. Unity's physics engine is not deterministic, so two machines running the same simulation will slowly drift apart, and every machine only finds out about the others' inputs after some delay. There is no single right way to handle this; each approach trades responsiveness, security, and complexity against each other.

This page compares the three common approaches so you can choose the one which suits your game.

| | Client authoritative | Server authoritative | Client-side prediction |
| --- | --- | --- | --- |
| **Responsive for the owner** | Yes | No, input waits a round trip | Yes |
| **Cheat resistant** | No | Yes | Yes |
| **Interactions between players** | Poor | Good | Good, with some corrections |
| **Complexity** | Low | Low | High |

## Client authoritative

The owning client runs physics for its own object and sends the result to everyone else. Other clients and the server only display what they receive.

**Setup:**

* Add a [NetworkTransform](../../fishnet-building-blocks/components/network-transform.md) to the object with **Client Authoritative** enabled.
* Set the NetworkTransform's **Component Configuration** to **Rigidbody** (or **Rigidbody2D**), so the Rigidbody is made kinematic on non-owners and the server, letting the NetworkTransform smooth it.
* Only apply forces to the object on the owner, by checking `IsOwner`.

**Good for:** co-op games, prototypes, and games where cheating isn't a concern.

**Things to know:** because each client simulates only its own object, collisions between two players' objects can look wrong, as each side sees the other one slightly in the past and cannot push it. The server also trusts whatever the client sends, so a modified client can move anywhere.

## Server authoritative

The server runs physics for all objects. Clients send their inputs to the server, usually with a [ServerRpc](../features/network-communication/remote-procedure-calls.md), and display the results the server sends back.

**Setup:**

* Add a NetworkTransform to the object with **Client Authoritative** disabled, and **Component Configuration** set to **Rigidbody** or **Rigidbody2D**.
* Clients send input to the server. The server applies forces in `FixedUpdate` or on the [TimeManager](../../fishnet-building-blocks/components/managers/time-manager.md) tick.

**Good for:** physics objects nobody controls directly, such as crates, balls, and doors, and slower paced games where a short input delay is acceptable.

**Things to know:** the owning client won't see their input take effect until it has reached the server and the result has come back, so controls feel delayed by the player's ping. For objects nobody controls, this is usually the best choice, as every client sees the same result and there is nothing to correct.

## Client-side prediction

The owning client runs physics on its own inputs straight away, while also sending those inputs to the server. The server runs the same inputs and sends back the correct state. If the client's result was different, it is corrected and the inputs after it are replayed. See [What Is Client-Side Prediction](prediction/what-is-client-side-prediction.md) to learn more.

**Setup:**

* Set the TimeManager's **Physics Mode** to **TimeManager**, so physics are simulated on the network tick. See [Configuring TimeManager](prediction/configuring-timemanager.md).
* Use a [PredictionRigidbody](prediction/predictionrigidbody.md) and apply all forces through it rather than the Rigidbody, inside replicate methods. See [Creating Code](prediction/creating-code/).
* Use [NetworkColliders](prediction/using-networkcolliders.md) for triggers and collisions which affect gameplay, so their enter and exit events are correct when replaying.
* Smooth the graphics with a [NetworkTickSmoother](../../fishnet-building-blocks/components/tick-smoothers/networkticksmoother.md), since the root only moves on ticks and may be corrected.

**Good for:** competitive and fast paced games, such as shooters, racing, and sports games, where both responsiveness and security matter.

**Things to know:** prediction takes more work to set up, and every script that moves a predicted object needs to follow the replicate and reconcile rules. Interactions between two predicted objects controlled by different players will sometimes be corrected, as neither client can know the other's inputs in advance.

{% hint style="info" %}
If the object uses a CharacterController rather than a Rigidbody, disable the CharacterController while reconciling and enable it again afterwards. Otherwise it may keep its old position instead of the reconciled one.
{% endhint %}

## Mixing approaches

You don't need to pick one approach for the whole game. A common setup is to predict the players, while world physics objects such as crates are server authoritative, or predicted without an owner so players can push them. Objects which only need to look right locally, such as debris, don't need to be networked at all.

If physics objects are not networked but still need to stay in step with predicted objects on the client, see [Offline Rigidbodies](prediction/offline-rigidbodies.md).
