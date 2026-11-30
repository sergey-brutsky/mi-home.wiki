# MultimodeGateway (ZNDMWG03LM)

Version 3.0 API. Namespace `MiHomeLib.MqttGateway`.

## Setup

Prepare MQTT and passwordless administrative Telnet with MiHomeSetup. See the [gateway setup guide](./Gateway-Setup#multimode-gateway-multimode-gateway-2-and-aqara-hub-e1) for `make gw check/setup`, supported firmware, token/key options and troubleshooting. Gateway miIO features also require its DID (device ID), as used in the API example below.

## Discovery and lifetime

The constructor requires local miio access and an MQTT broker on the gateway. Discovery also reads the gateway's local device tables through telnet. Obtain the gateway DID when using its own MIoT settings.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MqttGateway;

public static class MultimodeGatewayWikiExample
{
    public static async Task RunAsync(string ip, string token, string did)
    {
        using var gateway = new MultimodeGateway(ip, token, did);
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
        await gateway.DiscoverDevicesAsync();
        Console.ReadLine();
    }
}
```

Use `await MiHomeLib.MiioDevices.MiotGenericDevice.GetDeviceIdByIpAsync(ip)` for optional local DID discovery. Network operations on gateway settings use Get/Set methods with Async counterparts. Metadata such as FirmwareVersion is obtained during miIO.info initialization.

Repeated discovery retains known device objects. Subscribe to device events during discovery. MQTT reconnects automatically. GetDevices returns a snapshot list, and GetDeviceById/GetDeviceByDid return null for a missing or differently typed device. Aqara Hub E1 supports Zigbee discovery; Multimode gateway discovery also includes supported BLE and Mesh devices.

Input buffers are bounded. Queue overflow can lose reports or button actions, and an affected discovery fails with IOException. Address the overload before retrying. Dispose the gateway at application shutdown. Executing application callbacks must finish themselves.

Arming delay accepts 0–60 seconds. Alarm duration accepts 0–2147483647 seconds. Volume levels are Silent, Low, Middle and High. Setting arming/alarm properties changes the hub's security behavior.

## Constructors

- `MultimodeGateway(string ip, string token, string did = "", int port = 1883)`.
- `MultimodeGateway(string ip, string token, string did, int port, ILoggerFactory loggerFactory)`.

## Logging

Pass an ILoggerFactory through the gateway constructor overload or set the default for subsequently created objects with `MiHomeLib.MiHomeLogging.SetLoggerFactory(loggerFactory)`. Logging providers are installed separately. Callback errors are logged, and Debug messages include protocol payloads. Review logs before sharing them.

## Properties

- `uint UptimeSeconds`.
- `string MiioVersion`.
- `string Mac`.
- `string FirmwareVersion`.
- `string Hardware`.
- `MiotGenericDevice.WifiSettings Wifi`.
- `MiotGenericDevice.NetifSettings Network`.

## Events

- `Func<GatewaySubDeviceBase, Task> OnDeviceDiscoveredAsync`.
- `Func<Task> OnConnectionLostAsync` — Raised when the MQTT connection to the gateway is lost; the library reconnects by itself
- `Func<Task> OnConnectionRestoredAsync` — Raised when the MQTT connection to the gateway is restored after a loss

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib.MqttGateway;

public static class MultimodeGatewayControlWikiExample
{
    public static Task SetAlarmVolumeAsync(MultimodeGateway gateway) =>
        gateway.SetAlarmVolumeForArmingModeAsync(MultimodeGateway.ArmingModeValue.Away, MultimodeGateway.VolumeLevelValue.Low);
}
```

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `bool GetLedEnabled()` — Enable/disable led indicator light Async counterpart `GetLedEnabledAsync`.
- `void SetLedEnabled(bool value)` — Sets LedEnabled on the gateway. Async counterpart `SetLedEnabledAsync`.
- `MultimodeGateway.ArmingModeValue GetArmingMode()` — Gateway arming mode: basic, home, away, sleep Async counterpart `GetArmingModeAsync`.
- `void SetArmingMode(MultimodeGateway.ArmingModeValue value)` — Sets ArmingMode on the gateway. Async counterpart `SetArmingModeAsync`.
- `MultimodeGateway.AlarmStateValue GetAlarmState()` — Gateway alarm state: no alarm, security alarm, non-security alarms Async counterpart `GetAlarmStateAsync`.
- `void SetAlarmState(MultimodeGateway.AlarmStateValue value)` — Sets AlarmState on the gateway. Async counterpart `SetAlarmStateAsync`.
- `byte GetDelayTimeForArmingMode(MultimodeGateway.ArmingModeValue armingMode)` — Get delay time before arming mode becomes effective Async counterpart `GetDelayTimeForArmingModeAsync`.
- `void SetDelayTimeForArmingMode(MultimodeGateway.ArmingModeValue armingMode, byte delayTime)` — Set delay time for specific arming mode Async counterpart `SetDelayTimeForArmingModeAsync`.
- `uint GetAlarmDurationForArmingMode(MultimodeGateway.ArmingModeValue armingMode)` — Get alarm duration time for specific arming mode Async counterpart `GetAlarmDurationForArmingModeAsync`.
- `void SetAlarmDurationForArmingMode(MultimodeGateway.ArmingModeValue armingMode, uint durationTime)` — Set delay time for specific arming mode Async counterpart `SetAlarmDurationForArmingModeAsync`.
- `MultimodeGateway.VolumeLevelValue GetAlarmVolumeForArmingMode(MultimodeGateway.ArmingModeValue armingMode)` — Get alarm volume for specific arming mode Async counterpart `GetAlarmVolumeForArmingModeAsync`.
- `void SetAlarmVolumeForArmingMode(MultimodeGateway.ArmingModeValue armingMode, MultimodeGateway.VolumeLevelValue volumeLevel)` — Set alarm volume for specific arming mode Async counterpart `SetAlarmVolumeForArmingModeAsync`.
- `void DiscoverDevices()` — Same as DiscoverDevicesAsync, blocks until the discovery has finished. Exceptions are thrown as they are, not wrapped into an AggregateException Async counterpart `DiscoverDevicesAsync`.
- `string DecodeMacAddress(string mac)`.
- `bool GetAccidentalDeletionEnabled()` — Enable lock to prevent accidental gateway deletion from you smart home system Async counterpart `GetAccidentalDeletionEnabledAsync`.
- `void SetAccidentalDeletionEnabled(bool value)` — Sets the gateway's accidental-deletion lock. Async counterpart `SetAccidentalDeletionEnabledAsync`.
- `List<GatewaySubDeviceBase> GetDevices()` — Sub-devices found so far
- `MqttGatewayBase.T GetDeviceById<T>(string deviceId)`.
- `MqttGatewayBase.T GetDeviceByDid<T>(string did)`.

## Value types

- `ArmingModeValue` values are `Basic = 0`, `Home = 1`, `Away = 2`, `Sleep = 3`.
- `AlarmStateValue` values are `NoAlarm = 0`, `SecurityAlarm = 1`, `NonSecurityAlarm = 2`.
- `VolumeLevelValue` values are `Silent = 0`, `Low = 1`, `Middle = 2`, `High = 3`.

- `MiotGenericDevice.WifiSettings` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Freq`.
- `MiotGenericDevice.NetifSettings` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `MultimodeGateway` named `device`.

```csharp
device.SetLedEnabledAsync(true).GetAwaiter().GetResult();
var value = device.GetLedEnabledAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
