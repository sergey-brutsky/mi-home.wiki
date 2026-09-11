Before working with this gateway you need to enable **development mode** on it, please [follow these instructions](https://www.domoticz.com/wiki/Xiaomi_Gateway_(Aqara)).\
Also check warnings about closed multicast ports, LAN requirements and virtual network adapters in the [project's README](https://github.com/sergey-brutsky/mi-home#setup-xiaomi-gateway-2).

Get devices attached to the gateway

```csharp
public static void Main()
{
    // gateway sid is optional, use it only when you have 2 or more gateways in your LAN
    // using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>", "<gateway sid>");
    using var gw2 = new XiaomiGateway2("<gateway ip>", "<gateway token>");
    {
        gw2.OnDeviceDiscoveredAsync += d =>
        {
            Console.WriteLine($"Detected device {d}");
            return Task.CompletedTask;
        };

        gw2.DiscoverDevices();
    }

    Console.ReadLine();
}
```

The gateway itself is also discovered as a sub-device of type `XiaomiMultifunctionalGateway2`

```csharp
gw2.OnDeviceDiscoveredAsync += d =>
{
    if (d is XiaomiMultifunctionalGateway2 gateway)
    {
        Console.WriteLine($"Ip: {gateway.Ip}");
        Console.WriteLine($"Rgb: {gateway.Rgb}");
        Console.WriteLine($"Illumination: {gateway.Illumination}");
        Console.WriteLine($"Protocol version: {gateway.ProtoVersion}");
    }

    return Task.CompletedTask;
};
```

Gateway light

```csharp
// Turn on the gateway light: red, green, blue (0-255) and brightness (0-100)
gw2.EnableLight(255, 0, 0, 50);

// Turn off the gateway light
gw2.DisableLight();

// Turn on the night light
gw2.EnableNightLight(0, 0, 255, 20);

// Turn off the night light
gw2.DisableNightLight();
```

Gateway sounds

```csharp
// Play built-in sound with volume 0-100
gw2.PlaySound(XiaomiGateway2.Sound.Doorbell, 50);

// Play custom (uploaded via MiHome app) sound, custom sound numbers start from 10001
gw2.PlayCustomSound(10001, 50);

// Stop playing sounds
gw2.SoundsOff();
```

Gateway arming (alarm)

```csharp
// Check if arming is on
Console.WriteLine(gw2.IsArmingOn());

// Turn arming on/off
gw2.SetArmingOn();
gw2.SetArmingOff();

// Get/set delay in seconds before arming becomes effective
Console.WriteLine(gw2.GetArmingWaitTime());
gw2.SetArmingWaitTime(30);

// Get/set alarm duration in seconds
Console.WriteLine(gw2.GetArmingOffTime());
gw2.SetArmingOffTime(60);

// Get/set alarm light blinking time in seconds
Console.WriteLine(gw2.GetArmingBlinkingTime());
gw2.SetArmingBlinkingTime(60);

// Get/set alarm volume 0-100
Console.WriteLine(gw2.GetArmingVolume());
gw2.SetArmingVolume(50);

// Get unix timestamp (seconds) when alarm was triggered last time
Console.WriteLine(gw2.GetArmingLastTimeTriggeredTimestamp());
```

Gateway radio

```csharp
// Get list of radio channels {Id, Url}
foreach (var channel in gw2.GetRadioChannels()) Console.WriteLine(channel);

// Add custom radio channel, id must be > 1024
gw2.AddRadioChannel(1025, "http://<radio stream url>");

// Play radio channel with volume 0-100
gw2.PlayRadio(1025, 30);

// Stop playing radio
gw2.StopRadio();

// Remove custom radio channel
gw2.RemoveRadioChannel(1025);

// Remove all custom radio channels
gw2.RemoveAllRadioChannels();
```

Developer key

```csharp
// Get developer key (used to send commands to sub-devices like plugs)
Console.WriteLine(gw2.GetDeveloperKey());

// Set developer key, must be exactly 16 characters long
gw2.SetDeveloperKey("<16 chars key>");
```

Every synchronous method has an `Async` counterpart, e.g. `await gw2.PlaySoundAsync(XiaomiGateway2.Sound.Doorbell, 50);`

Logging (optional)

```csharp
XiaomiGateway2.SetLoggerFactory(LoggerFactory.Create(builder => builder.AddConsole()));