Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

```csharp
var plug = new XiaomiSmartPlug2Euro("ip", "token");

// Get plug info
Console.WriteLine(plug);

// Turn on plug
plug.TurnOn();

// Turn off plug
plug.TurnOff();

// Toggle plug power
plug.TogglePower();

// Set power on state to the value that has been before electricity outage
plug.DefaultPowerOnState = XiaomiSmartPlug2Euro.PowerOnState.RestoreLast;

// Get power on state of the plug
Console.WriteLine(plug.DefaultPowerOnState);

// Check state of the plug fault/no faults
Console.WriteLine(plug.DeviceFaultState);

// Enable charging protection 
plug.ChargingProtectionEnabled = true;

// Get charging protection status
Console.WriteLine(plug.ChargingProtectionEnabled);

// Set charging protection threshold to 2 watts
plug.ChargingProtectionPowerThreshold = 2;

// Get charging protection threshold 
Console.WriteLine(plug.ChargingProtectionPowerThreshold);

// Set charging protection time in minutes
plug.ChargingProtectionTime = 10;

// Get charging protection time in minutes
Console.WriteLine(plug.ChargingProtectionTime);

// Enable cycling functionality
plug.CyclingEnabled = true;

// Check if cycling functionality is enabled
Console.WriteLine(plug.CyclingEnabled);

// Set cycling to the following values
// 5 minutes on then 6 minutes off, repeat cycle 8 times
// in the end of cycle turn off the plug
plug.CycleData = (5, 6, XiaomiSmartPlug2Euro.CycleState.TurnOff, 8);

// Get cycling data
Console.WriteLine(plug.CycleData);

// Enable lock for physical button on the plug
plug.PhysicalControlBlocked = false;

// Get state of physical button locked/unlocked
Console.WriteLine(plug.PhysicalControlBlocked);

// Enable limit for plug power
plug.MaxPowerLimitEnabled = true;

// Check if power limit of the plug is enabled
Console.WriteLine(plug.MaxPowerLimitEnabled);

// Set power plug limit in watts
plug.MaxPowerThreshold = 2000;

// Get power plug limit in watts
Console.WriteLine(plug.MaxPowerThreshold);

// Get current electric power of the plug
Console.WriteLine(plug.CurrentElectricPower);
```
