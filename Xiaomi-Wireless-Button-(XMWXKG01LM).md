# XiaomiWirelessButtonBle (XMWXKG01LM)

<img src="https://cnbj1.fds.api.xiaomi.com/iotweb-product-center/9095.png" alt="Xiaomi XMWXKG01LM Bluetooth button" width="150">

Available since MiHomeLib 4.1.0 in the `MiHomeLib.Devices` namespace.

## Gateway support

The button is discovered as a BLE device by [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), and [Multimode Gateway 2 Global](./Multimode-Gateway-2-Global). The gateway must forward MIoT reports over MQTT. See the [gateway setup guide](./Gateway-Setup).

The model identifier is `lumi.remote.mcn001` and the BLE product ID (PDID) is `9095`.

## Receiving reports

Pair the button in Mi Home before running discovery. Subscribe to `OnDeviceDiscoveredAsync` before calling `DiscoverDevicesAsync()`. Keep the gateway instance alive while listening. The example uses `MultimodeGateway` and subscribes to every discovered button of this model.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;
using MiHomeLib.MqttGateway;

await using var gateway = new MultimodeGateway("<gateway IP>", "<gateway token>");

gateway.OnDeviceDiscoveredAsync += discovered =>
{
    if (discovered is XiaomiWirelessButtonBle button)
    {
        Console.WriteLine(button);

        button.OnClickAsync += click =>
        {
            Console.WriteLine($"{button.DeviceId}: {click}");
            return Task.CompletedTask;
        };

        button.OnBatteryPercentChangeAsync += change =>
        {
            Console.WriteLine(
                $"{button.DeviceId}: battery {change.Current}% at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };
    }

    return Task.CompletedTask;
};

await gateway.DiscoverDevicesAsync();

Console.WriteLine("Press Enter to stop listening.");
Console.ReadLine();
```

To listen to a specific button, compare `button.DeviceId` with its DID, which starts with `blt.`.

## Device behavior

The library handles single clicks, double clicks, and long presses from MIoT `event_occured` reports. Battery level updates when the gateway forwards a MIoT `properties_changed` report for service `2`, property `1003`. Until the first valid battery report, `BatteryPercent` has its default value of `0` and `ToString()` displays `Battery Percent: Unknown`.

## Properties

- `string DeviceId` — Device identifier (DID) used by the gateway.
- `string? Mac` — BLE MAC address assigned during discovery.
- `XiaomiWirelessButtonBle.ClickArg? LastClick` — Most recent recognized click. It is `null` until the first click report.
- `byte BatteryPercent` — Last reported battery level, from `0` to `100`.

## Events

- `Func<XiaomiWirelessButtonBle.ClickArg, Task> OnClickAsync` — Raised for each recognized click, including consecutive clicks of the same type. `LastClick` is updated before the event.
- `Func<ValueChange<byte>, Task> OnBatteryPercentChangeAsync` — Raised for each valid battery report, including repeated values. `Previous` and `Current` contain the values before and after the report. `TimestampUtc` is the report reception time in UTC.

## Value types

- `ClickArg.SingleClick = 1012` — Single click.
- `ClickArg.DoubleClick = 1013` — Double click.
- `ClickArg.LongPressClick = 1014` — Long press.

[Wiki home](./Home) · [Gateway setup](./Gateway-Setup) · [Device MIoT specification](https://home.miot-spec.com/en/spec/lumi.remote.mcn001)