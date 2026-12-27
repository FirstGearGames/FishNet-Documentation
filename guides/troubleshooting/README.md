---
description: >-
  This section will go over common limitations and issues you may run into, how
  to debug networking problems, and where and how to ask for help.
---

# Troubleshooting

Networking bugs can be harder to track down than regular bugs, because the problem may only appear on one side of the connection, or only when there is latency. This page gives you a process to follow when something isn't working, and shows you where to go if you are still stuck.

## 1. Check the common issues first

Most problems have been run into by someone before. Before debugging, take a look through these pages:

* [FAQ](frequently-asked-questions-faq.md): answers to the most common questions, grouped by topic, such as objects not showing up on clients, SyncTypes not updating, RPCs not running, and what common warnings and errors mean.
* [Technical Limitations](technical-limitations.md): things FishNet does not support, or which behave differently than you might expect, such as SyncType callbacks on the host client.
* [Changes in API](../updating-fishnet/upgrading-api.md): if your project broke after updating FishNet, the API you are using may have been renamed or replaced.

Some of the issues people run into most often are:

* **Objects are not spawning on clients.** The object must be spawned by the server with `Spawn`, and its prefab must be in the NetworkManager's [spawnable prefabs](../../fishnet-building-blocks/scriptableobjects/spawnableprefabs/). Clients also cannot see objects they are not an observer of; see [Area of Interest](../features/observers/).
* **A ServerRpc is not running.** By default, only the owner of an object may call its ServerRpcs. Use `[ServerRpc(RequireOwnership = false)]` if any client should be able to call it, and see [Ownership](../features/ownership/).
* **A SyncType is not updating.** SyncTypes only send changes made on the server, and must be declared as `readonly` fields. See [SyncTypes](../features/network-communication/synchronizing/).
* **A type cannot be sent over the network.** See the list of [supported types](../features/data-serialization/#supported-types).
* **Code works in the host but not on a separate client.** The host is both a server and a client, so code which wrongly runs on the server can appear to work. Always test with a separate client as well; see [Testing with Multiple Editors](../../tutorials/simple/testing-with-multiple-editors.md).

## 2. Debug the problem

If the common issues don't cover your problem, narrow it down:

1. **Read the console.** FishNet logs warnings and errors when something is used incorrectly, and these usually name the object and the cause. Make sure the console isn't collapsing or filtering out messages, and read the first error rather than the last, as later errors are often caused by the first.
2. **Raise the log level.** You can make FishNet log informational messages as well as warnings and errors with a [LevelLoggingConfiguration](../../fishnet-building-blocks/scriptableobjects/levelloggingconfiguration.md), and the [DebugManager](../../fishnet-building-blocks/components/managers/debugmanager.md) has extra options for tracking down RPC and serialization problems.
3. **Find out which side is wrong.** Add `Debug.Log` calls which include `IsServerStarted`, `IsClientStarted`, and `IsOwner`, so you can see whether the code is running on the side you expect. See [Executing on Server or Client](../features/server-and-client-identification/executing-on-server-or-client.md).
4. **Test with latency.** Many problems only appear when messages take time to arrive, such as reading a SyncVar before it has been received. [Simulate a bad connection](../../tutorials/simple/simulating-bad-network-connections.md) to reproduce them locally.
5. **Reduce the problem.** Remove scripts and objects until the problem goes away. The last thing you removed is usually the cause. If you can reproduce it in a new, empty project, you've also made a great bug report.

{% hint style="warning" %}
If **Error Pause** is enabled in the Unity console, the editor will pause whenever an error is logged. A paused editor stops sending and receiving network messages, which can cause disconnects and make it look like a different problem.
{% endhint %}

## 3. Ask for help

If you are still stuck, the community is happy to help.

* **Discord:** the [official Discord server](https://discord.gg/Ta9HgDh4Hj) is the fastest place to get help. Search the server first, as your question may have been answered already, then ask in the help channel.
* **GitHub Issues:** if you believe you have found a bug in FishNet, open an issue on [GitHub](https://github.com/FirstGearGames/FishNet/issues). See [Creating Bug Reports](creating-bug-reports/) for what to include.
* **GitHub Discussions:** feature requests and suggestions go in [GitHub Discussions](https://github.com/FirstGearGames/FishNet/discussions).

When asking for help, include:

* Your FishNet version, Unity version, and the transport you are using.
* What you expected to happen, and what actually happened.
* Whether the problem happens on the server, a client, the host, or all of them.
* The full text of any errors or warnings, including the stack trace.
* The relevant code, pasted as text in a code block rather than as a screenshot.

The more of these you include, the faster someone will be able to help you.
