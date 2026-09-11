Before working with this gateway you need to open telnet, expose MQTT broker and extract token, please [follow these instructions](https://github.com/sergey-brutsky/mi-home#setup-xiaomi-multimode-gateway-same-for-multimode-gateway-2).

To be able to utilise gateway features like led control/access mode you need to find out "did" (device id) of the gateway.\
Check code bellow as an example
```csharp
var did = MiotGenericDevice.GetDeviceIdByIp("<gateway ip here>");
```

Get devices attached to the gateway

```csharp
public static void Main()
{
    using var gw = new MultimodeGateway2Global("<gateway ip>", "<gateway token>", "<did>");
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
var relay = gw.GetDeviceByDid<AqaraT1WithNeutral>("<did>");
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

// Get connection type: LAN, Wireless2G, Wireless5G
Console.WriteLine(gw.AccessMode);

// Set connection type
gw.AccessMode = MultimodeGateway2Base.AccessModeValue.Wireless5G;

// Get do not disturb mode state (led indicator is off during specific hours)
Console.WriteLine(gw.DoNotDisturbModeEnabled);

// Set do not disturb mode state
gw.DoNotDisturbModeEnabled = true;

// Get do not disturb effective time
Console.WriteLine(gw.DoNotDisturbEffectiveTime);

// Set do not disturb effective time from 22:05 till 08:10
gw.DoNotDisturbEffectiveTime = (22, 5, 8, 10);

// Get led indicator brightness 0-100
Console.WriteLine(gw.LedIndicatorBrightness);

// Set led indicator brightness
gw.LedIndicatorBrightness = 50;
```

Logging (optional)

```csharp
MultimodeGateway2Global.SetLoggerFactory(LoggerFactory.Create(builder => builder.AddConsole()));