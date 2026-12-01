---
description: >-
  Heathen's Steamworks transport connects FishNet to Steam Networking Sockets
  using the Foundation for Steamworks package from Heathen Engineering.
---

# Heathen Steamworks (Steam)

## Description

Heathen Steamworks is a third-party transport made by Heathen Engineering and is not maintained by the Fish-Networking team. It ships as a sample (**SteamNetworkingSockets (FishNet)**) inside Heathen's Foundation for Steamworks package and connects FishNet to Steam Networking Sockets.\
\
Peers are always addressed by Steam identity (a SteamID64), never by a raw IP address. The server can use either the Steam client networking interface or the Steam Game Server interface.

{% hint style="info" %}
For support, see the [Heathen knowledge base](https://kb.heathenengineering.com/assets/steamworks) or the [Heathen Discord](https://discord.gg/RMGtDXV).
{% endhint %}

***

## Features

* Steam Networking Sockets transport addressed by Steam ID.
* Host as a listen server or run as a dedicated server.
* Listen servers choose between the Steam client interface and the Steam Game Server interface.
* Reliable and unreliable sending, matching the channel FishNet asks for.
* Configurable maximum client count.

***

## Compatibility

The sample's assembly is limited to the Unity Editor, Windows, macOS and Linux standalone builds.

<table data-full-width="false" data-search="false"><thead><tr><th width="149">System</th><th width="198">Supported?</th></tr></thead><tbody><tr><td>Windows</td><td><mark style="color:green;">Fully Supported</mark></td></tr><tr><td>MacOS</td><td><mark style="color:green;">Fully Supported</mark></td></tr><tr><td>Linux</td><td><mark style="color:green;">Fully Supported</mark></td></tr><tr><td>Web</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>IOS</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>Android</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>Xbox</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>PlayStation</td><td><mark style="color:red;">Not Supported</mark></td></tr><tr><td>Nintendo</td><td><mark style="color:red;">Not Supported</mark></td></tr></tbody></table>

***

## How to install

The transport only compiles when FishNet, Steamworks.NET and Heathen's Foundation for Steamworks are all installed in the project.

1. Import FishNet.
2. Install Steamworks.NET and Heathen's Foundation for Steamworks (see the [Heathen knowledge base](https://kb.heathenengineering.com/assets/steamworks)).
3. In the Package Manager, select the Foundation for Steamworks package, open its **Samples** tab and import **SteamNetworkingSockets (FishNet)**.

***

## How to set up

1. Add **SteamTransport** to your NetworkManager's GameObject.
2. Assign it to the [TransportManager](../components/managers/transportmanager/).
3. Make sure Steam is initialized by Foundation for Steamworks before you start FishNet.

{% hint style="warning" %}
If you enable **Steam Game Listen Server**, the Steam Game Server API must be initialized. While it is not, the server side of the transport does not send or receive.
{% endhint %}

***

## Settings

### :gear: **Steam Game Listen Server**

> When true, a listen server (client and server in the same process) uses the Steam Game Server APIs. When false, it uses the Steam client API. Default is false.
>
> A client always uses the client interface and a dedicated server always uses the Game Server interface, regardless of this setting.

### :gear: **Address**

> The Steam ID of the host to connect to. Must be a SteamID64 number.

### :gear: **Maximum Clients**

> The most remote clients the server accepts at once. Further connections are kicked. Default is 4095.

***

## How clients connect

Clients connect by the host's SteamID64, written as a plain number (for example `76561198000000000`), through Steam Networking Sockets. Set it on the **Address** field, or at runtime with `SetClientAddress` on the transport or through the NetworkManager's TransportManager. If the address is not a valid number, the client logs an error and stops.

Because connections are made by Steam identity, no port or IP address is used.
