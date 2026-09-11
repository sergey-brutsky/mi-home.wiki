## For Xiaomi Gateway 2

##### This is BLE device, Xiaomi Gateway 2 supports only ZigBee devices.

## For Multimode Gateway / Multimode Gateway 2

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        if (d is PtxWirelessSwitchBle device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            // Click type can be SingleClick/DoubleClick/LongPressClick (press & hold more than 5 seconds)
            device.OnClickAsync += clickArg =>
            {
                Console.WriteLine($"Click: {clickArg}");
                return Task.CompletedTask;
            };

            // Unfortunately battery percentage is not available for this device,
            // only "low battery" event is exposed
            device.OnLowBatteryAsync += () =>
            {
                Console.WriteLine("Low battery");
                return Task.CompletedTask;
            };

            // Mac address of the BLE device
            Console.WriteLine($"Mac: {device.Mac}");
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}