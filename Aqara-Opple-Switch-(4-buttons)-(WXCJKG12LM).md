## For Xiaomi Gateway 2

##### This device is not supported by Xiaomi Gateway 2.

## For Multimode Gateway / Multimode Gateway 2 / Aqara Hub E1

`AqaraOppleFourButtonsWirelesSwitch` inherits from `AqaraOppleTwoButtonsWirelesSwitch`, so buttons 1 and 2 events are available as well.

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraOppleFourButtonsWirelesSwitch device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            // Click type can be SingleClick/DoubleClick/TripleClick/LongPressHold/LongPressRelease
            device.OnButton1ClickAsync += clickArg =>
            {
                Console.WriteLine($"Button 1: {clickArg}");
                return Task.CompletedTask;
            };

            device.OnButton2ClickAsync += clickArg =>
            {
                Console.WriteLine($"Button 2: {clickArg}");
                return Task.CompletedTask;
            };

            device.OnButton3ClickAsync += clickArg =>
            {
                Console.WriteLine($"Button 3: {clickArg}");
                return Task.CompletedTask;
            };

            device.OnButton4ClickAsync += clickArg =>
            {
                Console.WriteLine($"Button 4: {clickArg}");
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
```

**Note**: the switch must be in "wireless" mode (paired directly with the gateway), otherwise button events will not be sent.