# Xiaomi Gateway 3 naming

The XiaomiGateway3 wrapper has been removed from version 3.0. Use `MiHomeLib.MqttGateway.MultimodeGateway` for this gateway. Replace old constructors, typed discovery events and per-gateway device namespaces using the migration guide. Device discovery now uses OnDeviceDiscoveredAsync and the shared types in MiHomeLib.Devices.

[Multimode Gateway setup and API](./Multimode-Gateway) · [Migration guide](./Migration-3.0) · [Release notes](./Release-Notes-3.0)
