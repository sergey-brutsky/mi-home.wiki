## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraSmartHumanBodySensor device && device.Sid == "<specific sid here>")
        {
            Console.WriteLine(device.ToString());

            device.OnMotionAsync += () =>
            {
                Console.WriteLine($"Motion detected at {device.MotionDate}");
                return Task.CompletedTask;
            };

            // No motion period in seconds passed as an argument
            device.OnNoMotionAsync += seconds =>
            {
                Console.WriteLine($"No motion for {seconds} seconds");
                return Task.CompletedTask;
            };

            // Current status ("motion"), illuminance in lux, last motion date and battery voltage
            Console.WriteLine($"Status: {device.Status}");
            Console.WriteLine($"Lux: {device.Lux}");
            Console.WriteLine($"No motion: {device.NoMotion}");
            Console.WriteLine($"Motion date: {device.MotionDate}");
            Console.WriteLine($"Voltage: {device.Voltage}V");
        }

        return Task.CompletedTask;
    };

    gw2.DiscoverDevices();
}
```

## For Multimode Gateway / Multimode Gateway 2 / Aqara Hub E1

##### This device is not supported by these gateways yet. Please contribute to support.