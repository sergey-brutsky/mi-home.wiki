**This page is deprecated.**

`XiaomiGateway3` class is marked as obsolete and will be removed in next releases.\
It is a thin wrapper over `MultimodeGateway`, please use it instead.

See [Multimode Gateway](./Multimode-Gateway) page for the up-to-date documentation.

```csharp
// Old (obsolete)
using var gw3 = new XiaomiGateway3("<gateway ip>", "<gateway token>", "<did>");

// New
using var gw = new MultimodeGateway("<gateway ip>", "<gateway token>", "<did>");