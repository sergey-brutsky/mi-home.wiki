Before working with this gateway you need to open telnet, expose MQTT broker and extract token, please [follow these instructions](https://github.com/sergey-brutsky/mi-home#setup-xiaomi-multimode-gateway-same-for-multimode-gateway-2).

To be able to utilise gateway features like led control/arming mode you need to find out "did" (device id) of the gateway.\
Check code bellow as an example
```csharp
var did = MiotGenericDevice.GetDeviceIdByIp("<gateway ip here>");
```

Get devices attached to the gateway

```csharp
public static void Main()
{
    // did is optional if you only need to discover sub-devices
    using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");
    {
        gw.OnDeviceDiscoveredAsync += d =>
        {
            Console.WriteLine($"Detected device {d}");
            return Task.CompletedTask;
        };

        gw.DiscoverDevices();
    }

    Console.ReadLine();
}
```

Get discovered devices later

```csharp
// All discovered devices
foreach (var device in gw.GetDevices()) Console.WriteLine(device);

// Specific device by did (returns null if not found or type mismatch)
var plug = gw.GetDeviceByDid<XiaomiMiSmartPowerPlugCN>("<did>");
```

MioT functions

```csharp
// Get device uptime
Console.WriteLine(gw.UptimeSeconds);

// Get device miio protocol version
Console.WriteLine(gw.MiioVersion);

// Get device firmware version
Console.WriteLine(gw.FirmwareVersion);

// Get device hardware version
Console.WriteLine(gw.Hardware);

// Get accidental deletion lock state
Console.WriteLine(gw.AccidentalDeletionEnabled);

// Set accidental deletion lock state
gw.AccidentalDeletionEnabled = true;

// Get led indicator state
Console.WriteLine(gw.LedEnabled);

// Set led indicator state
gw.LedEnabled = false;

// Get arming mode: Basic, Home, Away, Sleep
Console.WriteLine(gw.ArmingMode);

// Set arming mode
gw.ArmingMode = MultimodeGateway.ArmingModeValue.Away;

// Get alarm state: NoAlarm, SecurityAlarm, NonSecurityAlarm
Console.WriteLine(gw.AlarmState);

// Reset alarm state
gw.AlarmState = MultimodeGateway.AlarmStateValue.NoAlarm;

// Get/set delay time (0-60 seconds) before specific arming mode becomes effective
Console.WriteLine(gw.GetDelayTimeForArmingMode(MultimodeGateway.ArmingModeValue.Away));
gw.SetDelayTimeForArmingMode(MultimodeGateway.ArmingModeValue.Away, 30);

// Get/set alarm duration (seconds) for specific arming mode
Console.WriteLine(gw.GetAlarmDurationForArmingMode(MultimodeGateway.ArmingModeValue.Away));
gw.SetAlarmDurationForArmingMode(MultimodeGateway.ArmingModeValue.Away, 120);

// Get/set alarm volume (Silent, Low, Middle, High) for specific arming mode
Console.WriteLine(gw.GetAlarmVolumeForArmingMode(MultimodeGateway.ArmingModeValue.Away));
gw.SetAlarmVolumeForArmingMode(MultimodeGateway.ArmingModeValue.Away, MultimodeGateway.VolumeLeveValue.High);
```

Logging (optional)

```csharp
MultimodeGateway.SetLoggerFactory(LoggerFactory.Create(builder => builder.AddConsole()));
```

**Note**: `XiaomiGateway3` class is obsolete, use `MultimodeGateway` instead.