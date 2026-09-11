## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is XiaomiSmartWirelessSwitch device && device.Sid == "<specific sid here>")
        {
            Console.WriteLine(device.ToString());

            device.OnClickAsync += () =>
            {
                Console.WriteLine("Single click");
                return Task.CompletedTask;
            };

            device.OnDoubleClickAsync += () =>
            {
                Console.WriteLine("Double click");
                return Task.CompletedTask;
            };

            device.OnLongPressAsync += () =>
            {
                Console.WriteLine("Long press");
                return Task.CompletedTask;
            };

            // Last status: click/double_click/long_click_press
            Console.WriteLine($"Status: {device.Status}, Voltage: {device.Voltage}V");
        }

        return Task.CompletedTask;
    };

    gw2.DiscoverDevices();
}
```

## For Multimode Gateway / Multimode Gateway 2 / Aqara Hub E1

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        if (d is XiaomiSmartWirelessSwitch device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            // Click type can be SingleClick/DoubleClick/TripleClick/QuadrupleClick/ManyClicks/LongPressHold/LongPressRelease
            device.OnClickAsync += clickArg =>
            {
                Console.WriteLine($"Click: {clickArg}");
                return Task.CompletedTask;
            };

            device.OnBatteryPercentChange += oldValue =>
            {
                Console.WriteLine($"Battery is {device.BatteryPercent}%");
                return Task.CompletedTask;
            };

            device.OnVoltageChangeAsync += oldValue =>
            {
                Console.WriteLine($"Voltage is {device.Voltage}V");
                return Task.CompletedTask;
            };

            device.OnChipTemperatureChangeAsync += oldValue =>
            {
                Console.WriteLine($"Chip temperature is {device.ChipTemperature}°C");
                return Task.CompletedTask;
            };

            device.OnLinkQualityChangeAsync += oldValue =>
            {
                Console.WriteLine($"Link quality is {device.LinqQuality}");
                return Task.CompletedTask;
            };
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}