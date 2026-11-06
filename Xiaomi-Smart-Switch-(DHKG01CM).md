## For Xiaomi Gateway 2

##### This is BLE Mesh device, Xiaomi Gateway 2 supports only ZigBee devices.

## For Multimode Gateway / Multimode Gateway 2

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        // Mesh devices have numeric did, e.g. "1063744008"
        if (d is XiaomiMeshWallSwitchSingleOpen device && device.Did == "<specific did here>")
        {
            Console.WriteLine(device.ToString());

            // Switch state On/Off, old value passed as an argument
            // State is unknown (false) until the first report from the device
            device.OnStateChangeAsync += oldValue =>
            {
                Console.WriteLine($"Switch is {(device.IsTurnedOn ? "on" : "off")}");
                return Task.CompletedTask;
            };

            // Physical click on the switch button
            device.OnClickAsync += () =>
            {
                Console.WriteLine("Button clicked");
                return Task.CompletedTask;
            };

            // Indicator light state, old value passed as an argument
            device.OnIndicatorLightChangeAsync += oldValue =>
            {
                Console.WriteLine($"Indicator light is {(device.IsIndicatorLightEnabled ? "on" : "off")}");
                return Task.CompletedTask;
            };

            // Turn switch on
            device.TurnOn();

            // Turn switch off
            device.TurnOff();

            // Toggle switch state
            device.Toggle();

            // WiredAndWireless - physical button and remote commands control the load
            // WirelessOnly - physical button doesn't control the load, it only triggers click events
            device.SetMode(XiaomiMeshWallSwitchSingleOpen.WirelessMode.WirelessOnly);

            // Turn indicator light on/off
            device.SetIndicatorLight(false);

            // Mac address of the device
            Console.WriteLine($"Mac: {device.Mac}");
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}
```

## For Aqara Hub E1

##### This device is not supported by Aqara Hub E1, it doesn't support BLE Mesh devices.
