---
description: >-
  A tutorial for creating a custom Authenticator, so clients must prove who they
  are before they can communicate with your server.
---

# Making a Custom Authenticator

Authentication lets your server decide whether a newly connected client is allowed to stay. Until a client passes authentication, the server ignores most of what it sends. Use it when you need a password, an account login, a session token from your backend, a version or ban check, or anything else that must succeed before a client can play.

In this tutorial we will build an authenticator where the client sends a token right after connecting, and the server validates it, replies with the result, and either accepts or kicks the client.

{% stepper %}
{% step %}
### Create the broadcasts

An authenticator communicates using [Broadcasts](../../guides/features/network-communication/broadcasts.md). We need one message from the client to the server holding the credentials, and one from the server back to the client with the result.

{% code title="AuthBroadcasts.cs" lineNumbers="true" %}
```csharp
using FishNet.Broadcast;

public struct TokenRequestBroadcast : IBroadcast
{
    public string Token;
}

public struct TokenResponseBroadcast : IBroadcast
{
    public bool Passed;
    public string Message;
}
```
{% endcode %}
{% endstep %}

{% step %}
### Create the Authenticator

Create a script which inherits from `Authenticator`. You must declare the abstract `OnAuthenticationResult` event; the [ServerManager](../../fishnet-building-blocks/components/managers/server-manager.md) subscribes to it automatically. Invoking it with `true` authenticates the connection, while `false` disconnects the client.

Override `InitializeOnce`, which is called once with the [NetworkManager](../../fishnet-building-blocks/components/managers/network-manager.md). Here we listen for the local client connecting, register the request broadcast on the server, and register the response broadcast on the client.

{% hint style="warning" %}
The server only accepts broadcasts from authenticated clients by default. The request broadcast arrives before the client is authenticated, so you must register it with `requireAuthentication` set to **false**. The same applies to the `requireAuthenticated` parameter when the server sends the response.
{% endhint %}

{% code title="TokenAuthenticator.cs" lineNumbers="true" %}
```csharp
using FishNet.Authenticating;
using FishNet.Connection;
using FishNet.Managing;
using FishNet.Transporting;
using System;
using UnityEngine;

public class TokenAuthenticator : Authenticator
{
    /// <summary>
    /// Called when a result is concluded for a connection. True if authentication passed.
    /// The ServerManager listens to this event automatically.
    /// </summary>
    public override event Action<NetworkConnection, bool> OnAuthenticationResult;

    /// <summary>
    /// Token the local client sends to the server. Set this before connecting.
    /// </summary>
    public string Token { get; set; } = "my-token";

    public override void InitializeOnce(NetworkManager networkManager)
    {
        base.InitializeOnce(networkManager);

        // Client: send the request as soon as we are connected.
        NetworkManager.ClientManager.OnClientConnectionState += ClientManager_OnClientConnectionState;
        // Client: listen for the server's answer.
        NetworkManager.ClientManager.RegisterBroadcast<TokenResponseBroadcast>(OnTokenResponseBroadcast);
        // Server: listen for requests. Not authenticated yet, so requireAuthentication must be false.
        NetworkManager.ServerManager.RegisterBroadcast<TokenRequestBroadcast>(OnTokenRequestBroadcast, false);
    }

    /// <summary>
    /// Client: called when the local client connection state changes.
    /// </summary>
    private void ClientManager_OnClientConnectionState(ClientConnectionStateArgs args)
    {
        // Only send once the connection has started.
        if (args.ConnectionState != LocalConnectionState.Started)
            return;

        TokenRequestBroadcast request = new()
        {
            Token = Token
        };
        NetworkManager.ClientManager.Broadcast(request);
    }

    /// <summary>
    /// Server: received when a client sends its token.
    /// </summary>
    private void OnTokenRequestBroadcast(NetworkConnection conn, TokenRequestBroadcast request, Channel channel)
    {
        // Authenticated connections should never send this again. Treat it as an attack.
        if (conn.IsAuthenticated)
        {
            conn.Disconnect(true);
            return;
        }

        bool passed = ValidateToken(request.Token);

        TokenResponseBroadcast response = new()
        {
            Passed = passed,
            Message = passed ? "Authentication complete." : "Authentication failed."
        };
        // requireAuthenticated must be false, the client is not authenticated yet.
        NetworkManager.ServerManager.Broadcast(conn, response, false);

        /* Invoke the result after sending the response so the message
         * reaches the client before it is kicked on failure. */
        OnAuthenticationResult?.Invoke(conn, passed);
    }

    /// <summary>
    /// Client: received after the server concludes authentication.
    /// </summary>
    private void OnTokenResponseBroadcast(TokenResponseBroadcast response, Channel channel)
    {
        Debug.Log(response.Message);
    }

    /// <summary>
    /// Server: returns true if the token is valid.
    /// </summary>
    private bool ValidateToken(string token)
    {
        // Replace with a real check, see the security tips below.
        return !string.IsNullOrEmpty(token) && token == "my-token";
    }
}
```
{% endcode %}

{% hint style="info" %}
The server calls `OnRemoteConnection(NetworkConnection)` on your authenticator when a client connects. You may override it if you prefer the server to send the client a request first, but it is optional. In this tutorial the client sends its token on its own.
{% endhint %}
{% endstep %}

{% step %}
### Handle the host client

When running as host, the local client goes through the same authenticator, so it is authenticated too. In this tutorial the host client simply sends its token like any other client, so no extra code is needed as long as the token is valid.

If you would rather let the host skip your normal check, FishNet ships an example in `FishNet/Demos/Authenticator/Scripts`. `HostAuthenticator` generates a random hash on the server, and the host client sends that hash instead of its credentials by calling `TryAuthenticateAsClientHost()`. `PasswordAuthenticator` shows how to build on it.
{% endstep %}

{% step %}
### Add it to the NetworkManager

Add your `TokenAuthenticator` component to the same game object as your NetworkManager. The [ServerManager](../../fishnet-building-blocks/components/managers/server-manager.md) has an **Authenticator** field, so drag your component into it. If the field is left empty, the ServerManager looks for an `Authenticator` component on its own game object.

You can also assign one from code with `ServerManager.SetAuthenticator`, which initializes it.
{% endstep %}

{% step %}
### Reading the result

On the client, the response broadcast tells you whether authentication passed, as shown in `OnTokenResponseBroadcast` above. You can show an error message or return to a menu there.

On the server, `ServerManager.OnAuthenticationResult` is raised with the connection and the result, which is useful for loading player data after a client passes.

{% code title="AuthenticationListener.cs" lineNumbers="true" %}
```csharp
using FishNet;
using FishNet.Connection;
using UnityEngine;

public class AuthenticationListener : MonoBehaviour
{
    private void OnEnable()
    {
        InstanceFinder.ServerManager.OnAuthenticationResult += ServerManager_OnAuthenticationResult;
    }

    private void OnDisable()
    {
        if (InstanceFinder.ServerManager != null)
            InstanceFinder.ServerManager.OnAuthenticationResult -= ServerManager_OnAuthenticationResult;
    }

    private void ServerManager_OnAuthenticationResult(NetworkConnection conn, bool passed)
    {
        Debug.Log($"Client {conn.ClientId} authentication passed: {passed}");
    }
}
```
{% endcode %}

{% hint style="info" %}
Set `TokenAuthenticator.Token` before starting the client connection, for example after your login screen has collected it.
{% endhint %}
{% endstep %}
{% endstepper %}

## Security tips

* Never trust the client. Always validate on the server, and never decide the result on the client.
* Do not hard code secrets like the example token. Instead, issue a session token from your backend when the player logs in, send it in the request, and have the server verify it with your backend before invoking `OnAuthenticationResult`.
* Never send passwords without encryption.
* Disconnect clients which send the request when already authenticated.
* Always invoke `OnAuthenticationResult` for every request, otherwise the connection stays unauthenticated and keeps occupying a slot.
