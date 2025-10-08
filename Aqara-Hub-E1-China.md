Before working with this gateway you need to open telnet port, please [follow these instructions](https://gist.github.com/zvldz/1bd6b21539f84339c218f9427e022709#aqara-hub-e1-zhwg16lm-usb-stick).

To be able to utilise gateway features like led control/accidental deletion control/wifi repeater you need to find out "did" (device id).\
Check code bellow as an example
```csharp
var did = MiotGenericDevice.GetDeviceIdByIp("<device ip here>");
```
 
