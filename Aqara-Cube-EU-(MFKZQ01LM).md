## For Xiaomi Gateway 2

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraCubeSensor cube && cube.Sid == "<specific sid here>")
        {
            Console.WriteLine(cube.ToString());

            // Status can be Rotated/Move/Flip90/Flip180/TapTwice/ShakeAir/Undefined
            cube.OnStatusChangedAsync += status =>
            {
                Console.WriteLine($"Cube status: {status}");

                if (status == AqaraCubeSensor.CubeStatus.Rotated)
                {
                    // Rotate.Shift is a rotation angle, Rotate.Value is a rotation time
                    Console.WriteLine($"Rotated: shift {cube.Rotate.Shift}, value {cube.Rotate.Value}");
                }

                return Task.CompletedTask;
            };

            // Current status and battery voltage
            Console.WriteLine($"Status: {cube.Status}, Voltage: {cube.Voltage}V");
        }

        return Task.CompletedTask;
    };

    gw2.DiscoverDevices();
}
```

## For Multimode Gateway / Multimode Gateway 2 / Aqara Hub E1

##### This device is not supported by these gateways yet. Please contribute to support.