---
description: >-
  Serialization and deserialization of data for the purpose of sending it across
  the network.
---

# Data Serialization

Anytime you use a type within a [communication ](../../high-level-overview/terminology/communicating.md)Fish-Networking automatically recognizes you wish to send the type over the network, and will create a serializer for it. FishNet will only attempt to automatically serialize public fields and properties. You do not need to perform any extra steps for this process, but if you would like to exclude such fields from being serialized use `[ExcludeSerialization]` above the field.

For example, _Name_ and _Level_ will be sent over the network but not _Victories_.

```csharp
public class PlayerStat
{
    public string Name;
    public int Level;
    [ExcludeSerialization]
    public int Victories;
}

[ServerRpc]
public void RpcPlayerStats(PlayerStat stats){}
```

Fish-Networking is also capable of serializing inherited values. In the type _MonsterStat_ below, _Health, Name, and Level_ will automatically serialize.

```csharp
public class Stat
{
    public float Health;
}
public class MonsterStat : Stat
{
    public string Name;
    public int Level;
}
```

In very rare cases a data type cannot be automatically serialized; a _Sprite_ is a good example of this. It would be very difficult and expensive to serialize the actual image data and send that over the network. Instead, you could store your sprites in a collection and send the collection index, or perhaps you could create a [custom serializer](custom-serializers-guides/).

## Supported types

The types below can be used in [RPCs](../network-communication/remote-procedure-calls.md), [SyncTypes](../network-communication/synchronizing/), [broadcasts](../network-communication/broadcasts.md), and anywhere else data is sent over the network, without any extra work.

### Built-in types

| Category      | Types                                                                                                                                           |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| C# primitives | `bool`, `byte`, `sbyte`, `char`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`, `double`, `decimal`, `string`                      |
| Other C# types | `Guid`, `DateTime`, `ArraySegment<byte>`                                                                                                       |
| Unity types   | `Vector2`, `Vector3`, `Vector4`, `Vector2Int`, `Vector3Int`, `Quaternion`, `Color`, `Color32`, `Rect`, `Plane`, `Ray`, `Ray2D`, `Matrix4x4`, `LayerMask` |
| FishNet types | `NetworkObject`, `NetworkBehaviour` (and any class inheriting from it), `NetworkConnection`, `GameObject`, `Transform`, `Channel`               |

{% hint style="warning" %}
When `Channel` is the last parameter of an RPC, it is not sent as data. FishNet uses it to choose which channel the RPC is sent on, and the receiver gets the channel the RPC arrived on. To send a `Channel` value as data, put it in a struct or class, or don't make it the last parameter.
{% endhint %}

### Automatically generated types

FishNet will also generate serializers for the following, as long as the types they contain are supported as well:

* Enums.
* Arrays, such as `int[]` or `MyStruct[]`. This includes jagged arrays such as `int[][]`, and arrays of nullable types such as `int?[]`.
* `List<T>`, `HashSet<T>`, and `Dictionary<TKey, TValue>`. These can hold arrays, such as `List<int[]>`.
* Nullable value types, such as `int?`, `Vector3?`, or `MyStruct?`. These can also be used as fields in your own types, and inside collections such as `List<int?>`.
* Your own classes and structs. Only public fields and properties are serialized, and classes must have a parameterless constructor.

{% hint style="info" %}
Jagged arrays and arrays of nullable types are supported from FishNet 4.7.4 onward. On older versions, use a `List<int[]>` or a `List<int?>` instead.
{% endhint %}

### Sending object references

`NetworkObject`, `NetworkBehaviour`, `GameObject`, and `Transform` are not sent as copies of the object. Only an ID is sent, which the receiver uses to look up its own copy of the object.

* The object must be spawned over the network, or be a prefab added to your [spawnable prefabs](../../../fishnet-building-blocks/scriptableobjects/spawnableprefabs/).
* A `GameObject` must have a `NetworkObject` or `NetworkBehaviour` on it.
* A `Transform` must have a `NetworkObject` on the same GameObject. A child Transform without its own NetworkObject will be received as null.
* If the receiving client cannot see the object, such as when it has been hidden by an [observer condition](../observers/), the value will be received as null.

### Unsupported types

The following types cannot be serialized automatically. You will need to send them a different way, or write a [custom serializer](custom-serializers-guides/).

* Components which are not a `NetworkBehaviour`, such as `Rigidbody`, `Animator`, or your own `MonoBehaviour` scripts.
* Unity assets such as `Sprite`, `Texture`, `Material`, `Mesh`, or `AudioClip`. Store these in a collection on both sides and send the index instead.
* Interfaces and abstract classes. See [Interface Serializers](custom-serializers-guides/interface-serializers.md) and [Inheritance Serializers](custom-serializers-guides/inheritance-serializers.md).
* Your own generic types, such as `MyClass<T>`. Only the built-in collections listed above, and `Nullable<T>`, are supported.
* Multidimensional arrays, such as `int[,]`. Use a single-dimension array and calculate the index instead.
* Parameters passed with `ref` or `out`.

{% hint style="info" %}
If FishNet cannot create a serializer for a type, it will usually log an error in the console when your scripts compile, naming the type it could not serialize.

Multidimensional arrays such as `int[,]` are an exception. They compile without an error, but log a "Write method not found" error when sent, and are received as null.
{% endhint %}

### The ExcludeSerialization attribute

{% tabs %}
{% tab title="Description" %}
This attribute is part of the `FishNet.CodeGenerating` namespace, and may be used to prevent a field from being serialized by FishNet's automatic serializer and thus sent over the network when using your own types.&#x20;
{% endtab %}

{% tab title="Example" %}
This simple example shows how to use **ExcludeSerialization** to _hide_ a field from FishNet's automatic serialization.

```csharp
public class PlayerStats
{
    public float Health;
    public float MoveSpeed;
    /* In this example ControllerIndex is only used
     * for local multiplayer. This data does not need to be sent
     * over the network so it's been marked with ExcludeSerialization. */
    [ExcludeSerialization]
    public int ControllerIndex;
}
```
{% endtab %}
{% endtabs %}
