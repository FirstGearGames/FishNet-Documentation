---
description: >-
  How to set up a smooth first person camera and arm rig for a networked
  player, including players using client-side prediction.
---

# First Person Camera and Arms

First person games are very sensitive to camera jitter, since the camera is the player's whole view of the world. This guide shows a setup which stays smooth with ticked movement and [client-side prediction](../../guides/features/prediction/), where the player's root can be corrected during reconciliation.

The setup is made up of three parts:

* **The player prefab**, which holds the networked root and an empty, smoothed **camera target**.
* **The camera**, which is a separate object rather than a child of the player, and follows the camera target.
* **The first person arms**, which are a child of the camera.

## Why the camera is separate

Objects moved on the network tick, and especially predicted objects, move in steps and can be snapped to a corrected position during a reconcile. If the camera is a child of the player's root, every one of those steps and corrections is felt directly by the camera.

Instead, a [NetworkTickSmoother](../../fishnet-building-blocks/components/tick-smoothers/networkticksmoother.md) smooths an empty target object between ticks, and the camera follows that target every frame. The camera never touches the networked root directly.

## Setting up the player prefab

1. On your player prefab, add an empty child object to the root named **CameraTarget**, and place it where the player's eyes should be.
2. Add a **NetworkTickSmoother** component to **CameraTarget** and set:
   * **Target Transform** to the player's root.
   * **Detach On Start** and **Attach On Stop** to **true**, so the target is moved out from under the root while the object is spawned.
   * **Adaptive Interpolation** to **Off** under **Controller**, with an **Interpolation Value** of **1** or **2** ticks. A small, flat amount keeps the view responsive.
   * Consider unchecking **Rotation** under **Smoothed Properties**. See [Handling rotation](#handling-rotation) below.

{% hint style="warning" %}
Don't place the arm rig, or any other visuals which should follow the camera, on the player prefab. Visuals for other players to see, such as the full body model, can stay on the player prefab as normal.
{% endhint %}

## Setting up the camera

Create a camera prefab which is not a child of the player, and spawn it locally for the owner only, as shown in [Instantiating a Local Camera](../getting-started/setting-up-a-camera/instantiating-a-local-camera.md). Place your first person arm rig as a child of this camera, so the arms always move exactly with the view.

The camera follows the target in `LateUpdate`, so it moves after the smoother has updated the target for that frame.

```csharp
using UnityEngine;

public class FirstPersonCamera : MonoBehaviour
{
    [SerializeField]
    private float _lookSensitivity = 2f;

    private Transform _cameraTarget;
    private Transform _playerRoot;
    private float _pitch;

    public void SetTargets(Transform cameraTarget, Transform playerRoot)
    {
        _cameraTarget = cameraTarget;
        _playerRoot = playerRoot;
    }

    private void Update()
    {
        _pitch -= Input.GetAxis("Mouse Y") * _lookSensitivity;
        _pitch = Mathf.Clamp(_pitch, -89f, 89f);
    }

    private void LateUpdate()
    {
        if (_cameraTarget == null || _playerRoot == null)
            return;

        transform.SetPositionAndRotation(_cameraTarget.position, Quaternion.Euler(_pitch, _playerRoot.eulerAngles.y, 0f));
    }
}
```

The player creates the camera when the local client gains ownership, and destroys it again when the player stops.

```csharp
using FishNet.Object;
using UnityEngine;

public class PlayerCamera : NetworkBehaviour
{
    [SerializeField]
    private FirstPersonCamera _cameraPrefab;
    [SerializeField]
    private Transform _cameraTarget;
    [SerializeField]
    private float _lookSensitivity = 2f;

    private FirstPersonCamera _camera;

    public override void OnStartClient()
    {
        if (!IsOwner)
            return;

        _camera = Instantiate(_cameraPrefab);
        _camera.SetTargets(_cameraTarget, transform);
    }

    public override void OnStopClient()
    {
        if (_camera != null)
            Destroy(_camera.gameObject);
    }

    private void Update()
    {
        if (!IsOwner)
            return;

        // Turn the root immediately so looking around never waits for a tick.
        transform.Rotate(0f, Input.GetAxis("Mouse X") * _lookSensitivity, 0f);
    }
}
```

{% hint style="info" %}
Assign the **CameraTarget** object to `_cameraTarget` in the inspector. Because **Detach On Start** moves it out of the player while spawned, keep the reference in a field rather than searching the player's children for it at runtime.
{% endhint %}

## Handling rotation

Looking around should feel instant, so rather than smoothing the root's rotation between ticks, the root is turned in `Update` and the camera reads that rotation in `LateUpdate`. This is why unchecking **Rotation** under the smoother's **Smoothed Properties** is often a good idea: the camera already gets an up to date rotation every frame.

If your player uses [client-side prediction](../../guides/features/prediction/), the server also needs to know which way the player is facing. Send the root's yaw as part of your replicate data, and apply it to the root inside your replicate method, so that the server and reconciles end up with the same rotation the owner is already showing.

## Summary

* The arm rig goes on the camera, never on the player prefab.
* The camera is separate from the player and follows a smoothed **CameraTarget** in `LateUpdate`.
* The **CameraTarget** uses a **NetworkTickSmoother** with detach and reattach enabled, adaptive interpolation off, and 1 to 2 ticks of interpolation.
* Rotation is applied to the root in `Update` and read by the camera in `LateUpdate`, rather than being smoothed.
