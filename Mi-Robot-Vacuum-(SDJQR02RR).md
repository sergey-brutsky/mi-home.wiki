Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Discover vacuums in your LAN (optional)

```csharp
XiaomiRobotVacuumCleanerV1.OnDiscovered += (ip, type, serial, token) =>
{
    Console.WriteLine($"Vacuum found: ip {ip}, serial {serial}, token {token}");
};

XiaomiRobotVacuumCleanerV1.DiscoverDevices();
```

Work with the vacuum

```csharp
var vacuum = new XiaomiRobotVacuumCleanerV1("ip", "token");

// Get vacuum info (state, battery, fan speed, cleaning time, cleaned area, etc)
Console.WriteLine(vacuum);

// Start cleaning
vacuum.Start();

// Pause cleaning
vacuum.Pause();

// Stop cleaning
vacuum.Stop();

// Start spot cleaning
vacuum.Spot();

// Go to the dock station
vacuum.Home();

// Find the vacuum via voice notification
vacuum.FindMe();
```

Every synchronous method has an `Async` counterpart, e.g. `await vacuum.StartAsync();`