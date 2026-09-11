## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraDualWallSwitch device && device.Sid == "<specific sid here>")
        {
            Console.WriteLine(device.ToString());

            // Channel status passed as an argument
            device.OnSwitchChannelLeftAsync += status =>
            {
                Console.WriteLine($"Left channel: {status}");
                return Task.CompletedTask;
            };

            device.OnSwitchChannelRightAsync += status =>
            {
                Console.WriteLine($"Right channel: {status}");
                return Task.CompletedTask;
            };

            // Current status of both channels ("idle" until first event received)
            Console.WriteLine($"Left: {device.StatusLeft}, Right: {device.StatusRight}");
        }

        return Task.CompletedTask;
    };

    gw2.DiscoverDevices();
}
```

## For Multimode Gateway / Multimode Gateway 2 / Aqara Hub E1

##### This device is not supported by these gateways yet. Please contribute to support.