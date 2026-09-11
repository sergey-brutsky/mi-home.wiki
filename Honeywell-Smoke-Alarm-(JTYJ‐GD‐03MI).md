## For Xiaomi Gateway 2

##### This is BLE sensor, Xiaomi Gateway 2 supports only ZigBee devices.

## For Multimode Gateway / Multimode Gateway 2

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        if (d is XiaomiSmokeSensorGuard device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            // Old value passed as an argument, state can be SmokeDetected/NoSmokeDetected/Unknown
            device.OnSmokeChangeAsync += oldValue =>
            {
                Console.WriteLine($"Smoke state is {device.Smoke}");
                return Task.CompletedTask;
            };

            device.OnBatteryPercentChangeAsync += oldValue =>
            {
                Console.WriteLine($"Battery is {device.BatteryPercent}%");
                return Task.CompletedTask;
            };

            // Mac address of the BLE device
            Console.WriteLine($"Mac: {device.Mac}");
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}