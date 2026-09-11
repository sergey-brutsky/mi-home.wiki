Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Discover humidifiers in your LAN (optional)

```csharp
XiaomiAirHumidifierV1.OnDiscovered += (ip, type, serial, token) =>
{
    Console.WriteLine($"Humidifier found: ip {ip}, serial {serial}, token {token}");
};

XiaomiAirHumidifierV1.DiscoverDevices();
```

Work with the humidifier

```csharp
var humidifier = new XiaomiAirHumidifierV1("ip", "token");

// Get humidifier info (power, mode, temperature, humidity, etc)
Console.WriteLine(humidifier);

// Check if humidifier is turned on
Console.WriteLine(humidifier.IsTurnedOn());

// Turn on humidifier
humidifier.PowerOn();

// Turn off humidifier
humidifier.PowerOff();

// Get device mode: Silent, Medium, High
Console.WriteLine(humidifier.GetDeviceMode());

// Set device mode
humidifier.SetMode(XiaomiAirHumidifierV1.Mode.Medium);

// Get temperature in celsius
Console.WriteLine(humidifier.GetTemperature());

// Get humidity percent
Console.WriteLine(humidifier.GetHumidity());

// Get target humidity percent
Console.WriteLine(humidifier.GetTargetHumidity());

// Get led brightness: Bright, Dim, Off
Console.WriteLine(humidifier.GetBrightness());

// Set led brightness
humidifier.SetBrightness(XiaomiAirHumidifierV1.Brightness.Dim);

// Check if buzzer is on
Console.WriteLine(humidifier.IsBuzzerOn());

// Turn buzzer on/off
humidifier.BuzzerOn();
humidifier.BuzzerOff();

// Check if child lock is on
Console.WriteLine(humidifier.IsChildLockOn());

// Turn child lock on/off
humidifier.ChildLockOn();
humidifier.ChildLockOff();
```

Every synchronous method has an `Async` counterpart, e.g. `await humidifier.PowerOnAsync();`