---
description: >-
  Fishworks.NET connects FishNet to Steam Networking Sockets using
  Steamworks.NET, with player hosting, dedicated servers and direct connections.
---

# Fishworks.NET (Steam)

## Description

Fishworks.NET is a community transport that connects FishNet to Steam Networking Sockets using [Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET).\
\
Players can host and join each other by SteamID through Valve's relay, dedicated servers can run on Steam's game server interface by Fake IP or public port, and clients can also connect directly by IPv4 or IPv6 address.

{% hint style="info" %}
Using Facepunch.Steamworks instead of Steamworks.NET? See [fishpunch-steam.md](fishpunch-steam.md "mention"). The two Steam libraries cannot share a project, since both declare the `Steamworks` namespace.
{% endhint %}

***

## Compatibility

<table data-full-width="false" data-search="false"><thead><tr><th width="149">System</th><th width="198">Supported?</th></tr></thead><tbody><tr><td>Windows</td><td><mark style="color:green;">Fully Supported</mark></td></tr><tr><td>MacOS</td><td><mark style="color:green;">Fully Supported</mark></td></tr><tr><td>Linux</td><td><mark style="color:green;">Fully Supported</mark></td></tr><tr><td>Web</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>IOS</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>Android</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>Xbox</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>PlayStation</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>Nintendo</td><td><mark style="color:red;">Not Supported</mark></td></tr></tbody></table>

***

## How to install

Fishworks.NET requires Unity 2021.3 or later, FishNet 4.5.7 or later, and Steamworks.NET 2025.164.1 or 2025.165.0.

1. Import FishNet.
2. In the Package Manager, select **+ > Install package from git URL** and add:\
   `https://github.com/maxkratt/fishworksnet.git`
3. Add **FishNet > Transport > Fishworks.NET** to your NetworkManager's GameObject and assign it to the [TransportManager](../components/managers/transportmanager/).

If your project does not have Steamworks.NET yet, press **Add Steamworks.NET** on the transport's inspector. Steamworks.NET must be installed as a package; a copy under `Assets` is not detected.

{% hint style="warning" %}
Fishworks.NET never initializes, updates or shuts down Steam. Your game must call `SteamAPI.Init()` before starting and `SteamAPI.RunCallbacks()` every frame, or use `GameServer.Init(...)` and `GameServer.RunCallbacks()` on a dedicated server. The **Shared** sample's `SteamBootstrap` shows how.
{% endhint %}

For full usage details and samples, visit the GitHub page: [https://github.com/maxkratt/fishworksnet](https://github.com/maxkratt/fishworksnet)

***

## Component settings

* **Addressing:** How the server is reached. The server and all clients must use the same mode. Default is Steam ID.
  * **Steam ID:** Clients connect using the host's SteamID64. No port forwarding is needed.
  * **IP Address:** Clients connect directly to an IPv4 or IPv6 address.
  * **Fake IP:** Clients connect through Valve's relay to the fake address Steam granted the server, so its real IP stays hidden.
* **Remote Steam ID:** Steam ID only. The SteamID64 of the host a client joins.
* **Remote Address:** IP Address and Fake IP only. The address a client connects to, such as `203.0.113.7:27015` or `[2001:db8::7]:27015`. Host names are not supported.
* **Virtual Port, or Port:** Steam's virtual port when using Steam ID, or the UDP port when using IP Address. Ignored by Fake IP. Default is 27015.
* **Bind Address:** IP Address servers only. The local address to listen on. Empty listens on every interface.
* **Relay Only:** Keeps Steam ID connections on Valve's relay, which hides players' IP addresses from each other. Turning it off allows direct connections, which can lower ping. Default is on.
* **Game Server:** Runs the server on Steam's game server interface, which needs no Steam client on the machine. Default is off.
* **Maximum Clients:** The most clients the server accepts at once. A host's own client takes one place. Default is 250.
* **Share Steam IDs:** Sends each client's SteamID to all other clients once FishNet authenticates it, read through `SharedSteamIds`. Set it the same on the server and every client. Default is off.

#### Advanced

* **Connecting Timeout:** How long a connection attempt may take. Default is 10 seconds.
* **Idle Timeout:** How long to wait without receiving anything before the connection is dropped. Default is 15 seconds.
* **Minimum Send Rate:** The lowest rate Steam sends at, per client. Raise it if large reliable sends are too slow. Default is 256 KiB/s.
* **Maximum Send Rate:** The highest rate Steam sends at. Default is 4 MiB/s.
* **Send Buffer Size:** The most data Steam may hold queued per connection. Default is 2 MiB.
* **Simulated Conditions:** Adds latency, jitter, loss, reordering and duplication to outgoing packets for testing. Default is off.

{% hint style="info" %}
For the timeout and send settings, zero uses Steam's own default.
{% endhint %}

#### Identity

The optional `SteamTicketAuthenticator` component can be added from the inspector. It only admits clients once Steam confirms their auth ticket and that they own the game.
