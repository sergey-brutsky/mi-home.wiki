```csharp
// To start working with your vacuum you need to extract ip and token first
// The easiest way is to use vevs mihome app

var vacuum = new XiaomiRobotVacuumX20Plus("ip", "token");

// start cleaning
vacuum.StartCleaning();

// pause cleaning (can be resumed later)
vacuum.Pause();

// stop cleaning (stops the cleaning task entirely, not just pause)
vacuum.StopCleaning();

// go to the dock station for charging
vacuum.GoHome();

// find the vacuum via voice/sound notification (locate my robot)
vacuum.FindMe();

// get info about vacuum wifi/network firmware/hardware etc
vacuum.ToString();
```