Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

```csharp
var purifier = new XiaomiSmartAirPurifier4Lite("ip", "token");

// Get purifier info
Console.WriteLine(purifier);

// Check if purifier is turned on
Console.WriteLine(purifier.IsTurnedOn);

// Turn on purifier
purifier.TurnOn();

// Turn off purifier
purifier.TurnOff();

// Toggle purifier power
purifier.TogglePower();

// Get device fault state: NoFaults, Motor, Pm25Sensor
Console.WriteLine(purifier.DeviceFaultState);

// Get operation mode: Auto, Sleep, Favorite
Console.WriteLine(purifier.Mode);

// Set operation mode
purifier.Mode = OperationMode.Sleep;

// Toggle operation mode
purifier.ToggleMode();

// Get relative humidity percent
Console.WriteLine(purifier.Humidity);

// Get PM2.5 density in µg/m³
Console.WriteLine(purifier.Pm25Density);

// Get temperature in celsius
Console.WriteLine(purifier.Temperature);

// Get air quality: Excellent, Good, Moderate, Poor, HeavyPollution, Hazardous
Console.WriteLine(purifier.AirQuality);

// Get filter life level percent
Console.WriteLine(purifier.FilterLifeLevel);

// Get filter used time in hours
Console.WriteLine(purifier.FilterUsedTime);

// Get filter left time in days
Console.WriteLine(purifier.FilterLeftTime);

// Reset filter life after filter replacement
purifier.ResetFilterLife();

// Get buzzer state
Console.WriteLine(purifier.BuzzerEnabled);

// Enable/disable buzzer
purifier.BuzzerEnabled = false;

// Get screen brightness: Off, Bright, Brightest
Console.WriteLine(purifier.ScreenBrightness);

// Set screen brightness
purifier.ScreenBrightness = ScreenBrightness.Bright;

// Get child lock state
Console.WriteLine(purifier.ChildLockEnabled);

// Enable/disable child lock
purifier.ChildLockEnabled = true;

// Get motor speed in RPM
Console.WriteLine(purifier.MotorSpeedRpm);

// Get fan level 0-14 (works in Favorite mode)
Console.WriteLine(purifier.FanLevel);

// Set fan level
purifier.FanLevel = 7;