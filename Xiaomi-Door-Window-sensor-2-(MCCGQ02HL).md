## For Xiaomi Gateway 3

```csharp
using var gw3 = new XiaomiGateway3("<gateway ip>", "<gateway token>");
{
    gw3.OnDeviceDiscovered += x =>
    {
        if(x is XiaomiDoorWindowSensor2 device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            device.OnContactChange += (oldContactState) => Console.WriteLine($"Door/Window contact is {device.Contact}");
            device.OnBatteryPercentChange += (oldBatteryValue) => Console.WriteLine($"Battery is {device.BatteryPercent}");
            device.OnLightChange += (oldLightValue) => Console.WriteLine($"Light is {device.Light}");
        }
    };

    gw3.DiscoverDevices();
}
```