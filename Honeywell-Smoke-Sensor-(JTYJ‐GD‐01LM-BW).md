## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is XiaomiHoneywellSmokeDetector device && device.Sid == "<specific sid here>")
        {
            Console.WriteLine(device.ToString());

            device.OnAlarmAsync += () =>
            {
                Console.WriteLine("Smoke alarm !");
                return Task.CompletedTask;
            };

            device.OnAlarmStoppedAsync += () =>
            {
                Console.WriteLine("Smoke alarm stopped");
                return Task.CompletedTask;
            };

            // Smoke density passed as an argument
            device.OnDensityChangeAsync += density =>
            {
                Console.WriteLine($"Smoke density is {density}");
                return Task.CompletedTask;
            };

            // Current alarm state and battery voltage
            Console.WriteLine($"Alarm: {device.Alarm}, Voltage: {device.Voltage}V");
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
        if (d is XiaomiHoneywellSmokeDetector device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            device.OnSmokeDetectedAsync += () =>
            {
                Console.WriteLine($"Smoke detected: {device.SmokeDetected}");
                return Task.CompletedTask;
            };

            // Old value passed as an argument
            device.OnSmokeDensityChangedAsync += oldValue =>
            {
                Console.WriteLine($"Smoke density is {device.SmokeDensity}%");
                return Task.CompletedTask;
            };

            // Fired when sensivity mode has been changed
            device.OnSmokeSensivityModeChanged += mode =>
            {
                Console.WriteLine($"Sensivity mode is {mode}");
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

            // Set sensor sensivity: NoSmoke, LowSmoke, MiddleSmoke
            device.SetSensivity(XiaomiHoneywellSmokeDetector.SensivityMode.MiddleSmoke);

            // Run self test of the sensor
            device.RunSelfTest();
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}