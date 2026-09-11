## For Xiaomi Gateway 2

##### This is BLE sensor, Xiaomi Gateway 2 supports only ZigBee devices.

## For Multimode Gateway / Multimode Gateway 2

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        if (d is XiaomiSmartHumanBodySensor2 device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            // Old value passed as an argument, motion state can be MotionWithLight/MotionWithoutLight
            device.OnMotionDetectedAsync += oldValue =>
            {
                Console.WriteLine($"Motion detected: {device.Motion}");
                return Task.CompletedTask;
            };

            // Only these intervals are exposed by the sensor: Idle120Seconds, Idle300Seconds
            device.OnNoMotionDetectedAsync += interval =>
            {
                Console.WriteLine($"No motion: {interval}");
                return Task.CompletedTask;
            };

            // Light state can be LightOn/LightOff
            device.OnLightChangeAsync += oldValue =>
            {
                Console.WriteLine($"Light is {device.Light}");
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