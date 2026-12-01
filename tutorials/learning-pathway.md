---
description: >-
  A suggested order for reading these docs, from your first networked project
  to shipping a game.
---

# Learning Pathway

There's a lot to learn when making a multiplayer game. This page suggests an order to work through the documentation so that each step builds on the last. You don't need to read everything before you start building; once you've finished a stage, try using what you've learned in a project of your own before moving on.

## 1. Understand the basics of networking

If you are new to multiplayer games, start by learning the core ideas and the words used throughout these docs.

* [Fundamentals](../guides/high-level-overview/fundamentals.md): how a networked game works at a high level.
* [Networking Models](../guides/high-level-overview/networking-models.md): dedicated servers, listen servers, and peer to peer.
* [Server, Client, Host](../guides/high-level-overview/terminology/server-client-host.md) and [Communicating](../guides/high-level-overview/terminology/communicating.md): the terms you'll see on almost every page.

## 2. Build your first networked project

Follow the [Getting Started](getting-started/) tutorial from start to finish. It walks you through installing FishNet, connecting, moving a player, spawning objects, using SyncVars, and setting up a camera.

## 3. Learn the core features

These are the features nearly every FishNet game uses. Read them in this order:

1. [Executing on Server or Client](../guides/features/server-and-client-identification/executing-on-server-or-client.md): checking which side your code is running on.
2. [NetworkObjects](../guides/features/networked-gameobjects-and-scripts/networkobjects/) and [NetworkBehaviour](../guides/features/networked-gameobjects-and-scripts/network-behaviour-guides.md): the building blocks of networked objects, and the order their callbacks run in.
3. [Spawning and Despawning](../guides/features/networked-gameobjects-and-scripts/spawning/): creating networked objects at runtime.
4. [Ownership](../guides/features/ownership/): giving a client control over an object.
5. [Remote Procedure Calls](../guides/features/network-communication/remote-procedure-calls.md) and [SyncTypes](../guides/features/network-communication/synchronizing/): the two main ways of sending data.
6. [Data Serialization](../guides/features/data-serialization/): which types can be sent, and how to send your own.
7. [Network State Events](../guides/features/network-callbacks.md): reacting to the server starting, clients connecting, and more.

## 4. Practice common tasks

The [Common Tasks](simple/) tutorials cover things most projects need, such as [starting connections from code](simple/starting-fishnets-connections.md), [making a custom player spawner](simple/making-a-custom-player-spawner/), [testing with multiple editors](simple/testing-with-multiple-editors.md), and [simulating bad network connections](simple/simulating-bad-network-connections.md). Testing with latency early will save you from a lot of surprises later.

## 5. Structure your game

Once your gameplay is networked, learn how to organize it into scenes and control what each player can see.

* [Scene Management](../guides/features/scene-management/): loading and unloading scenes for all clients or only some of them.
* [Area of Interest](../guides/features/observers/): controlling which clients can see which objects.
* [Transports](../guides/high-level-overview/transports.md): choosing how your game connects, such as over Steam, a relay, or WebGL.

## 6. Make it feel responsive

Fast-paced games need to hide latency. These topics are more advanced, so make sure you're comfortable with the earlier stages first.

* [Prediction](../guides/features/prediction/): client-side prediction for responsive movement and physics.
* [Lag Compensation](../guides/features/lag-compensation/): making hits feel fair for players with higher ping.
* [Tick Smoothers](../fishnet-building-blocks/components/tick-smoothers/): smoothing the movement of objects updated on the tick.

## 7. Ship your game

* [Building a Dedicated Server](simple/building-a-dedicated-server.md) and [Server Hosting](../guides/server-hosting/): getting your server online.
* [Troubleshooting](../guides/troubleshooting/): what to do when something isn't working, and where to ask for help.

{% hint style="success" %}
Want to see how a complete game is put together? Take a look at the [Complete Games](complete-games.md) and the [Demos](../guides/demos.md) included with FishNet.
{% endhint %}
