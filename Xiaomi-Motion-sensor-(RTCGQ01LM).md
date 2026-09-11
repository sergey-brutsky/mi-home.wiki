## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is XiaomiSmartHumanBodySensor device && device.Sid == "<specific sid here>")
        {
            Console.WriteLine(device.ToString());

            device.OnMotionAsync += () =>
            {
                Console.WriteLine("Motion detected");
                return Task.CompletedTask;
            };

            // No motion period in seconds passed as an argument, possible values 60/120/180/300/600/1800
            device.OnNoMotionAsync += seconds =>
            {
                Console.WriteLine($"No motion for {seconds} seconds");
                return Task.CompletedTask;
            };

            // Battery voltage
            Console.WriteLine($"Voltage: {device.Voltage}V");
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
        if (d is XiaomiSmartHumanBodySensor device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            device.OnMotionDetectedAsync += () =>
            {
                Console.WriteLine("Motion detected");
                return Task.CompletedTask;
            };

            // Fired when there is no motion for 1 or 2 minutes after the last motion
            device.OnNoMotionDetectedAsync += interval =>
            {
                Console.WriteLine($"No motion: {interval}"); // NoMotionForOneMinute / NoMotionForTwoMinutes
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