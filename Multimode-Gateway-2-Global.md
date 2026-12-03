# MultimodeGateway2Global (ZNDMWG04LM)

Version 4.0 API. Namespace `MiHomeLib.MqttGateway`.

## Setup

Prepare MQTT and passwordless administrative Telnet with MiHomeSetup. See the [gateway setup guide](./Gateway-Setup#multimode-gateway-multimode-gateway-2-and-aqara-hub-e1) for `make gw check/setup`, supported firmware, token/key options and troubleshooting. Gateway miIO features also require its DID (device ID), as used in the API example below.

## Discovery and lifetime

The constructor makes no network requests. `DiscoverDevicesAsync` connects to the MQTT broker and reads the gateway's local device tables through telnet; `ConnectAsync` connects explicitly when the caller wants to check the connection first. Obtain the gateway DID when using its own MIoT settings.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib;
using MiHomeLib.MqttGateway;

public static class MultimodeGateway2GlobalWikiExample
{
    public static async Task RunAsync(string ip, string token, string did)
    {
        await using var gateway = new MultimodeGateway2Global(new MqttGatewayOptions
        {
            Ip = ip,
            Token = token,
            Did = did,
        });
        gateway.OnDeviceDiscoveredAsync += device =>
        {
            Console.WriteLine(device);
            return Task.CompletedTask;
        };
        gateway.OnConnectionLostAsync += () =>
        {
            Console.WriteLine("MQTT connection lost");
            return Task.CompletedTask;
        };
        gateway.OnConnectionRestoredAsync += () =>
        {
            Console.WriteLine("MQTT connection restored");
            return Task.CompletedTask;
        };
        await gateway.ConnectAsync();
        await gateway.DiscoverDevicesAsync();
        Console.ReadLine();
    }
}
```

Use `await MiHomeLib.MiioDevices.MiotGenericDevice.GetDeviceIdByIpAsync(ip)` for optional local DID discovery. All gateway operations are asynchronous and accept an optional `CancellationToken`. `FirmwareVersion`, `Mac`, `Wifi` and `Network` come from `await GetInfoAsync()`; the constructor caches nothing.

Repeated discovery retains known device objects. Subscribe to device events during discovery. MQTT reconnects automatically. `GetDevices` returns an `IReadOnlyList` snapshot, and `GetDeviceById` returns null for a missing or differently typed device. Aqara Hub E1 supports Zigbee discovery; Multimode gateway discovery also includes supported BLE and Mesh devices.

Input buffers are bounded. Queue overflow can lose reports or button actions, and an affected discovery fails with IOException. Address the overload before retrying. Dispose the gateway at application shutdown. Executing application callbacks must finish themselves.

DND times use (startHour, startMinute, endHour, endMinute), with hours 0–23 and minutes 0–59. Indicator brightness is 0–100. AccessMode changes the hub connection type.

## Constructors

- `MultimodeGateway2Global(string ip, string token, string did)`.
- `MultimodeGateway2Global(MqttGatewayOptions options)`.

The constructor makes no network requests. `DiscoverDevicesAsync` connects the MQTT client and reads the local device tables; call `ConnectAsync` first when the connection should be checked explicitly.

## Logging

Set `LoggerFactory` in the options object, or set the default for subsequently created objects with `MiHomeLib.MiHomeLogging.SetLoggerFactory(loggerFactory)`. Logging providers are installed separately. Callback errors are logged, and Debug messages include protocol payloads. Review logs before sharing them.

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `FirmwareVersion`, `Hardware`, `Mac`, `Wifi` and `Network`.

## Events

- `Func<GatewaySubDeviceBase, Task> OnDeviceDiscoveredAsync`.
- `Func<Task> OnConnectionLostAsync` — Raised when the MQTT connection to the gateway is lost; the library reconnects by itself
- `Func<Task> OnConnectionRestoredAsync` — Raised when the MQTT connection to the gateway is restored after a loss

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib;
using MiHomeLib.MqttGateway;

public static class MultimodeGateway2GlobalControlWikiExample
{
    public static async Task ConfigureDndAsync(MultimodeGateway2Global gateway)
    {
        await gateway.SetDoNotDisturbModeEnabledAsync(true);
        await gateway.SetDoNotDisturbEffectiveTimeAsync(((ushort)22, (ushort)5, (ushort)8, (ushort)10));
    }
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<MultimodeGateway2Base.AccessModeValue> GetAccessModeAsync(CancellationToken cancellationToken = default)` — Gateway connection type: LAN, Wireless 2G, Wireless 5G.
- `Task SetAccessModeAsync(MultimodeGateway2Base.AccessModeValue value, CancellationToken cancellationToken = default)` — Sets AccessMode on the gateway.
- `Task<bool> GetDoNotDisturbModeEnabledAsync(CancellationToken cancellationToken = default)` — Do not distirb mode enable/disable, affects only led indicator glow in specific hours.
- `Task SetDoNotDisturbModeEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets DoNotDisturbModeEnabled on the gateway.
- `Task<(ushort startHour, ushort startMinute, ushort endHour, ushort endMinute)> GetDoNotDisturbEffectiveTimeAsync(CancellationToken cancellationToken = default)` — Time when led indicator will be off when do not disturb mode enabled.
- `Task SetDoNotDisturbEffectiveTimeAsync((ushort startHour, ushort startMinute, ushort endHour, ushort endMinute) value, CancellationToken cancellationToken = default)` — Sets DoNotDisturbEffectiveTime on the gateway.
- `Task<ushort> GetLedIndicatorBrightnessAsync(CancellationToken cancellationToken = default)` — Led indicator brightness is in range 0 - 100.
- `Task SetLedIndicatorBrightnessAsync(ushort value, CancellationToken cancellationToken = default)` — Sets LedIndicatorBrightness on the gateway.
- `Task ConnectAsync(CancellationToken cancellationToken = default)` — Connects the MQTT client explicitly. Discovery and the first publish call it automatically.
- `Task DiscoverDevicesAsync(CancellationToken cancellationToken = default)` — Connects if needed, subscribes to device reports and discovers the subdevices. Exceptions are thrown as they are, not wrapped into an AggregateException.
- `Task<bool> GetAccidentalDeletionEnabledAsync(CancellationToken cancellationToken = default)` — Enable lock to prevent accidental gateway deletion from you smart home system.
- `Task SetAccidentalDeletionEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets the gateway's accidental-deletion lock.
- `IReadOnlyList<GatewaySubDeviceBase> GetDevices()` — Read-only snapshot of the sub-devices found so far.
- `T? GetDeviceById<T>(string deviceId)` — Finds a discovered subdevice by DID; returns null when it is missing or its type differs from `T`.

## Related value types

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.
- `MultimodeGateway2Base.AccessModeValue` values are `LAN = 0`, `Wireless2G = 1`, `Wireless5G = 2`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MqttGateway.MultimodeGateway2Global(ip, token, did);
device.SetLedIndicatorBrightnessAsync(50).GetAwaiter().GetResult();
var value = device.GetLedIndicatorBrightnessAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
