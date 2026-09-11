## For Xiaomi Gateway 2

##### This device is not supported by Xiaomi Gateway 2.

## For Multimode Gateway / Multimode Gateway 2 / Aqara Hub E1

This is a dual channel relay, both channels can be controlled independently.

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraDualWirelessRelayCN relay && relay.Did == "<specific did here>")
        {
            Console.WriteLine(relay.ToString());

            // Channel state can be On/Off/Unknown
            relay.OnChannel1StateChangeAsync += () =>
            {
                Console.WriteLine($"Channel 1 state is {relay.Channel1}");
                return Task.CompletedTask;
            };

            relay.OnChannel2StateChangeAsync += () =>
            {
                Console.WriteLine($"Channel 2 state is {relay.Channel2}");
                return Task.CompletedTask;
            };

            // Old value in V passed as an argument
            relay.OnVoltageChangeAsync += oldValue =>
            {
                Console.WriteLine($"Voltage is {relay.Voltage}V");
                return Task.CompletedTask;
            };

            // Old value in W passed as an argument
            relay.OnLoadPowerChangeAsync += oldValue =>
            {
                Console.WriteLine($"Load power is {relay.LoadPower}W");
                return Task.CompletedTask;
            };

            relay.OnEnergyChangeAsync += oldValue =>
            {
                Console.WriteLine($"Energy is {relay.Energy}W");
                return Task.CompletedTask;
            };

            // Old value in mA passed as an argument
            relay.OnCurrentChangeAsync += oldValue =>
            {
                Console.WriteLine($"Current is {relay.Current}mA");
                return Task.CompletedTask;
            };

            // Control channel 1
            relay.Channel1PowerOn();
            relay.Channel1PowerOff();
            relay.Channel1ToggleState();

            // Control channel 2
            relay.Channel2PowerOn();
            relay.Channel2PowerOff();
            relay.Channel2ToggleState();

            // Restore previous state (or stay off) after electricity outage
            relay.SetPowerMemoryState(AqaraDualWirelessRelayCN.PowerMemoryState.Previous);

            // Enable "only one channel can be enabled at a time" logic.
            // If we enable channel 1, channel 2 will be automatically turned off and vice versa
            relay.SetInterlock(AqaraDualWirelessRelayCN.InterlockState.Enabled);

            // Current interlock state Enabled/Disabled/Unknown
            Console.WriteLine(relay.Interlock);
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}