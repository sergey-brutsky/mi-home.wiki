# AqaraHubE1China (ZHWG16LM)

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

public static class AqaraHubE1ChinaWikiExample
{
    public static async Task RunAsync(string ip, string token, string did)
    {
        await using var gateway = new AqaraHubE1China(new MqttGatewayOptions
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

Night-mode hours use (startHour, startMinute, endHour, endMinute). Hours are 0–23 and minutes 0–59. Hotspot SSID length is 0–32 characters and password length 0–50. Hotspot clients are returned as (ip, mac, name) tuples. Password reads return sensitive data.

## Constructors

- `AqaraHubE1China(string ip, string token, string did)`.
- `AqaraHubE1China(MqttGatewayOptions options)`.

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

public static class AqaraHubE1ChinaControlWikiExample
{
    public static async Task ConfigureNightModeAsync(AqaraHubE1China gateway)
    {
        await gateway.SetNightModeEnabledAsync(true);
        await gateway.SetNightModeEffectiveHoursAsync(((byte)22, (byte)5, (byte)8, (byte)10));
    }
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<bool> GetNightModeEnabledAsync(CancellationToken cancellationToken = default)` — Enable night mode (at night hours led will be turned off).
- `Task SetNightModeEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets NightModeEnabled on the gateway.
- `Task<(byte startHour, byte startMinute, byte endHour, byte endMinute)> GetNightModeEffectiveHoursAsync(CancellationToken cancellationToken = default)` — Setup night mode hours in the format hh:mm-hh:mm.
- `Task SetNightModeEffectiveHoursAsync((byte startHour, byte startMinute, byte endHour, byte endMinute) value, CancellationToken cancellationToken = default)` — Sets NightModeEffectiveHours on the gateway.
- `Task<bool> GetHotspotModeEnabledAsync(CancellationToken cancellationToken = default)` — Enable hotspot mode (act as a wifi repiter).
- `Task SetHotspotModeEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets HotspotModeEnabled on the gateway.
- `Task<string> GetHotspotNameAsync(CancellationToken cancellationToken = default)` — Change hotspot name (SSID).
- `Task SetHotspotNameAsync(string value, CancellationToken cancellationToken = default)` — Sets HotspotName on the gateway.
- `Task<string> GetHotspotPasswordAsync(CancellationToken cancellationToken = default)` — Change hotspot password 0-50 symbols.
- `Task SetHotspotPasswordAsync(string value, CancellationToken cancellationToken = default)` — Sets HotspotPassword on the gateway.
- `Task<(string ip, string mac, string name)[]> GetHotspotClientsAsync(CancellationToken cancellationToken = default)` — Hotspot clients list in the format [(ip, mac, name)].
- `Task ConnectAsync(CancellationToken cancellationToken = default)` — Connects the MQTT client explicitly. Discovery and the first publish call it automatically.
- `Task DiscoverDevicesAsync(CancellationToken cancellationToken = default)` — Connects if needed, subscribes to device reports and discovers the subdevices. Exceptions are thrown as they are, not wrapped into an AggregateException.
- `Task<bool> GetAccidentalDeletionEnabledAsync(CancellationToken cancellationToken = default)` — Enable lock to prevent accidental gateway deletion from you smart home system.
- `Task SetAccidentalDeletionEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets the gateway's accidental-deletion lock.
- `IReadOnlyList<GatewaySubDeviceBase> GetDevices()` — Read-only snapshot of the sub-devices found so far.
- `T? GetDeviceById<T>(string deviceId)` — Finds a discovered subdevice by DID; returns null when it is missing or its type differs from `T`.

## Related value types

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MqttGateway.AqaraHubE1China(ip, token, did);
device.SetNightModeEnabledAsync(true).GetAwaiter().GetResult();
var value = device.GetNightModeEnabledAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
