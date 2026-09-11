## For Xiaomi Gateway 2

To be able to send commands to this plug you need a **developer key** of the gateway, it is retrieved automatically by the library, but [development mode](https://www.domoticz.com/wiki/Xiaomi_Gateway_(Aqara)) must be enabled on the gateway.

```csharp
using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
{
    gw2.OnDeviceDiscoveredAsync += d =>
    {
        if (d is XiaomiMiSmartPowerPlugCN plug && plug.Sid == "<specific sid here>")
        {
            Console.WriteLine(plug.ToString());

            // Plug status on/off
            Console.WriteLine(plug.Status);

            // Is plug in use
            Console.WriteLine(plug.Inuse);

            // Load power in W
            Console.WriteLine(plug.LoadPower);

            // Power consumed in W
            Console.WriteLine(plug.PowerConsumed);

            // Voltage in V
            Console.WriteLine(plug.Voltage);

            // Turn plug on
            plug.TurnOn();

            // Turn plug off
            plug.TurnOff();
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
        if (d is XiaomiMiSmartPowerPlugCN plug && plug.Did == "<specific did here>")
        {
            Console.WriteLine(plug.ToString());

            // Plug state can be On/Off
            plug.OnStateChangeAsync += () =>
            {
                Console.WriteLine($"Plug state is {plug.State}");
                return Task.CompletedTask;
            };

            // Old value in W passed as an argument
            plug.OnLoadPowerChangeAsync += oldValue =>
            {
                Console.WriteLine($"Load power is {plug.LoadPower}W");
                return Task.CompletedTask;
            };

            // Max power in W
            Console.WriteLine(plug.MaxPower);

            // Turn plug on
            plug.PowerOn();

            // Turn plug off
            plug.PowerOff();

            // Toggle plug state
            plug.ToggleState();

            // Restore previous state (or stay off) after electricity outage
            plug.SetPowerMemoryState(XiaomiMiSmartPowerPlugCN.PowerMemoryState.Previous);

            // When load is less than 2W for half an hour, plug will turn off automatically
            plug.SetChargeProtection(XiaomiMiSmartPowerPlugCN.ChargeProtect.On);

            // Led indicator: AlwaysOn or TurnOffAtNightTime (from 21:00 till 09:00)
            plug.SetLedState(XiaomiMiSmartPowerPlugCN.LedState.TurnOffAtNightTime);
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}