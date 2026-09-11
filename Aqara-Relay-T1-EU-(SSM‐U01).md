## For Xiaomi Gateway 2

##### This device is not supported by Xiaomi Gateway 2.

## For Multimode Gateway / Multimode Gateway 2 / Aqara Hub E1

```csharp
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
{
    gw.OnDeviceDiscoveredAsync += d =>
    {
        if (d is AqaraT1WithNeutral relay && relay.Did == "<specific did here>")
        {
            Console.WriteLine(relay.ToString());

            // Relay state can be On/Off/Unknown
            relay.OnStateChangeAsync += () =>
            {
                Console.WriteLine($"Relay state is {relay.State}");
                return Task.CompletedTask;
            };

            // Old value in W passed as an argument
            relay.OnLoadPowerChangeAsync += oldValue =>
            {
                Console.WriteLine($"Load power is {relay.LoadPower}W");
                return Task.CompletedTask;
            };

            // Old value in kWh passed as an argument
            relay.OnPowerConsumptionChangeAsync += oldValue =>
            {
                Console.WriteLine($"Power consumption is {relay.PowerConsumption}kWh");
                return Task.CompletedTask;
            };

            // Turn relay on
            relay.PowerOn();

            // Turn relay off
            relay.PowerOff();

            // Toggle relay state
            relay.ToggleState();

            // Restore previous state (or stay off) after electricity outage
            relay.SetPowerMemoryState(AqaraT1WithNeutral.PowerMemoryState.Previous);

            // Set power mode of the external switch: Momentary or Toggle
            relay.SetPowerMode(AqaraT1WithNeutral.PowerMode.Toggle);

            // Warning ! Be very careful with this function.
            // If threshold (1-2200 watt) is reached, device falls into "protection" mode and stops working.
            // To reset it you need to press the button on the device or on the external switch.
            relay.SetPowerOverloadThreshold(2000);
        }

        return Task.CompletedTask;
    };

    gw.DiscoverDevices();
}