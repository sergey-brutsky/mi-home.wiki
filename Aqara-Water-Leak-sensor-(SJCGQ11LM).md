## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraWaterLeakSensor device && device.Sid == "<specific sid here>")
        {
            Console.WriteLine(device.ToString());

            device.OnLeakAsync += () =>
            {
                Console.WriteLine("Water leak detected");
                return Task.CompletedTask;
            };

            device.OnNoLeakAsync += () =>
            {
                Console.WriteLine("No water leak");
                return Task.CompletedTask;
            };

            // Current status "leak"/"no_leak" and battery voltage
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
        if (d is AqaraWaterLeakSensor device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            device.OnMoistureChangeAsync += () =>
            {
                Console.WriteLine($"Moisture detected: {device.Moisture}");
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