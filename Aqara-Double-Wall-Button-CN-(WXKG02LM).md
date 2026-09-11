## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraDualWallWirelessSwitch device && device.Sid == "<specific sid here>")
        {
            Console.WriteLine(device.ToString());

            // Left button
            device.OnLeftClickAsync += () =>
            {
                Console.WriteLine("Left single click");
                return Task.CompletedTask;
            };

            device.OnLeftDoubleClickAsync += () =>
            {
                Console.WriteLine("Left double click");
                return Task.CompletedTask;
            };

            device.OnLeftLongClickAsync += () =>
            {
                Console.WriteLine("Left long click");
                return Task.CompletedTask;
            };

            // Right button
            device.OnRightClickAsync += () =>
            {
                Console.WriteLine("Right single click");
                return Task.CompletedTask;
            };

            device.OnRightDoubleClickAsync += () =>
            {
                Console.WriteLine("Right double click");
                return Task.CompletedTask;
            };

            device.OnRightLongClickAsync += () =>
            {
                Console.WriteLine("Right long click");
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

##### This device is not supported by these gateways yet. Please contribute to support.