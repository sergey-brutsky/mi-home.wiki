# Worker Service

## When to use

A long-running service can bridge Xiaomi/Aqara devices to MQTT or Home Assistant, send notifications, or feed a dashboard, including on a Raspberry Pi. Discovering devices during startup makes them available to the rest of the application, while asynchronous shutdown lets the gateways stop network work and finish active event handlers cleanly.

## Create the project

```sh
dotnet new worker -n MyHome
cd MyHome
dotnet add package MiHomeLib
```

## Configuration

Configure gateways in `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "MiHomeLib": "Warning"
    }
  },
  "MiHome": {
    "Gateways": [
      {
        "Name": "home",
        "Kind": "XiaomiGateway2",
        "Ip": "192.168.1.10",
        "Token": "<32 hex characters>"
      },
      {
        "Name": "hub",
        "Kind": "MultimodeGateway",
        "Ip": "192.168.1.11",
        "Token": "<32 hex characters>",
        "Did": ""
      }
    ]
  }
}
```

| Field | Required for |
|---|---|
| `Name` | Every gateway; identifies it in `GatewayRegistry`. |
| `Kind` | Every gateway: `XiaomiGateway2`, `MultimodeGateway`, `MultimodeGateway2China`, `MultimodeGateway2Global`, or `AqaraHubE1China`. |
| `Ip`, `Token` | Every gateway. |
| `Did` | MQTT gateways; optional when the gateway device identifier is not available. |
| `GatewaySid` | `XiaomiGateway2`; optional when the gateway SID is not needed to select a gateway. |
| `MqttPort` | MQTT gateways; defaults to `1883`. |

Do not commit real gateway tokens. Use .NET user secrets or environment variables such as `MiHome__Gateways__0__Token`. See the [Gateway Setup guide](https://github.com/sergey-brutsky/mi-home/wiki/Gateway-Setup) for how to obtain a token and prepare a gateway.

## Code

### `GatewayOptions.cs`

```csharp
using System.Collections.Generic;

namespace MiHomeWorkerService;

public enum GatewayKind
{
    XiaomiGateway2,
    MultimodeGateway,
    MultimodeGateway2China,
    MultimodeGateway2Global,
    AqaraHubE1China,
}

public sealed class GatewayOptions
{
    public string Name { get; set; }
    public GatewayKind Kind { get; set; }
    public string Ip { get; set; }
    public string Token { get; set; }
    public string Did { get; set; } = "";
    public string GatewaySid { get; set; }
    public int MqttPort { get; set; } = 1883;
}

public sealed class MiHomeOptions
{
    public List<GatewayOptions> Gateways { get; set; } = new();
}
```

### `GatewayRegistry.cs`

```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using MiHomeLib.Devices;
using MiHomeLib.MqttGateway;
using MiHomeLib.XiaomiGateway2;

namespace MiHomeWorkerService;

public sealed class GatewayRegistry
{
    private readonly ConcurrentDictionary<string, IAsyncDisposable> _gateways = new(StringComparer.Ordinal);

    public event Func<string, DeviceEvent, Task> OnDeviceEventAsync;
    public IReadOnlyCollection<string> Names => _gateways.Keys.OrderBy(name => name, StringComparer.Ordinal).ToArray();

    internal void Add(string name, IAsyncDisposable gateway)
    {
        if (!_gateways.TryAdd(name, gateway))
            throw new InvalidOperationException($"A gateway named '{name}' is already registered.");
    }

    public XiaomiGateway2 GetXiaomiGateway2(string name)
    {
        var gateway = GetGateway(name);
        return gateway as XiaomiGateway2 ??
            throw new InvalidOperationException($"Gateway '{name}' is not a Xiaomi Gateway 2.");
    }

    public MqttGatewayBase GetMqttGateway(string name)
    {
        var gateway = GetGateway(name);
        return gateway as MqttGatewayBase ??
            throw new InvalidOperationException($"Gateway '{name}' is not an MQTT gateway.");
    }

    internal IAsyncDisposable[] GetAllGateways() => _gateways.Values.ToArray();

    internal Task ForwardDeviceEventAsync(string name, DeviceEvent deviceEvent)
    {
        var handlers = OnDeviceEventAsync;
        if (handlers is null) return Task.CompletedTask;
        return Task.WhenAll(handlers.GetInvocationList()
            .Cast<Func<string, DeviceEvent, Task>>()
            .Select(handler => handler(name, deviceEvent)));
    }

    private IAsyncDisposable GetGateway(string name)
    {
        if (name is null || !_gateways.TryGetValue(name, out var gateway))
            throw new KeyNotFoundException($"Gateway '{name}' was not found.");
        return gateway;
    }
}
```

### `GatewayHostedService.cs`

```csharp
using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using MiHomeLib.Devices;
using MiHomeLib.MqttGateway;
using MiHomeLib.XiaomiGateway2;

namespace MiHomeWorkerService;

public sealed class GatewayHostedService : BackgroundService
{
    private readonly MiHomeOptions _options;
    private readonly GatewayRegistry _registry;
    private readonly ILoggerFactory _loggerFactory;
    private readonly ILogger<GatewayHostedService> _logger;

    public GatewayHostedService(IOptions<MiHomeOptions> options, GatewayRegistry registry,
        ILoggerFactory loggerFactory, ILogger<GatewayHostedService> logger)
    {
        _options = options.Value;
        _registry = registry;
        _loggerFactory = loggerFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var startups = _options.Gateways.Select(gateway =>
            Task.Run(() => InitializeGatewayAsync(gateway, stoppingToken)));
        await Task.WhenAll(startups).ConfigureAwait(false);
        await Task.Delay(Timeout.Infinite, stoppingToken).ConfigureAwait(false);
    }

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        await base.StopAsync(cancellationToken).ConfigureAwait(false);
        await Task.WhenAll(_registry.GetAllGateways()
            .Select(gateway => gateway.DisposeAsync().AsTask())).ConfigureAwait(false);
    }

    private async Task InitializeGatewayAsync(GatewayOptions options, CancellationToken stoppingToken)
    {
        IAsyncDisposable gateway = null;
        try
        {
            stoppingToken.ThrowIfCancellationRequested();
            gateway = CreateGateway(options);
            SubscribeToEvents(options.Name, gateway);
            await DiscoverDevicesAsync(gateway, stoppingToken).ConfigureAwait(false);
            stoppingToken.ThrowIfCancellationRequested();
            _registry.Add(options.Name, gateway);
            gateway = null;
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
        {
            if (gateway is not null) await gateway.DisposeAsync().ConfigureAwait(false);
        }
        catch (Exception exception)
        {
            _logger.LogError(exception, "Failed to initialize gateway '{GatewayName}'.", options.Name);
            if (gateway is not null)
            {
                try { await gateway.DisposeAsync().ConfigureAwait(false); }
                catch (Exception disposalException)
                {
                    _logger.LogError(disposalException, "Failed to dispose gateway '{GatewayName}' after initialization failed.", options.Name);
                }
            }
        }
    }

    private IAsyncDisposable CreateGateway(GatewayOptions options) =>
        options.Kind switch
        {
            GatewayKind.XiaomiGateway2 =>
                new XiaomiGateway2(options.Ip, options.Token, options.GatewaySid, _loggerFactory),
            GatewayKind.MultimodeGateway =>
                new MultimodeGateway(options.Ip, options.Token, options.Did, options.MqttPort, _loggerFactory),
            GatewayKind.MultimodeGateway2China =>
                new MultimodeGateway2China(options.Ip, options.Token, options.Did, options.MqttPort, _loggerFactory),
            GatewayKind.MultimodeGateway2Global =>
                new MultimodeGateway2Global(options.Ip, options.Token, options.Did, options.MqttPort, _loggerFactory),
            GatewayKind.AqaraHubE1China =>
                new AqaraHubE1China(options.Ip, options.Token, options.Did, options.MqttPort, _loggerFactory),
            _ => throw new ArgumentOutOfRangeException(nameof(options.Kind), options.Kind, "Unsupported gateway kind."),
        };

    private void SubscribeToEvents(string name, IAsyncDisposable gateway)
    {
        if (gateway is XiaomiGateway2 gateway2)
        {
            gateway2.OnDeviceDiscoveredAsync += LogDiscoveredDeviceAsync;
            gateway2.OnDeviceEventAsync += deviceEvent => _registry.ForwardDeviceEventAsync(name, deviceEvent);
        }
        else if (gateway is MqttGatewayBase mqttGateway)
        {
            mqttGateway.OnDeviceDiscoveredAsync += LogDiscoveredDeviceAsync;
            mqttGateway.OnDeviceEventAsync += deviceEvent => _registry.ForwardDeviceEventAsync(name, deviceEvent);
        }
        else
        {
            throw new InvalidOperationException($"Unsupported gateway implementation '{gateway.GetType().FullName}'.");
        }
    }

    private Task LogDiscoveredDeviceAsync(GatewaySubDeviceBase device)
    {
        _logger.LogInformation("Discovered {Device}", device.ToString());
        return Task.CompletedTask;
    }

    private static Task DiscoverDevicesAsync(IAsyncDisposable gateway, CancellationToken cancellationToken) =>
        gateway switch
        {
            XiaomiGateway2 gateway2 => gateway2.DiscoverDevicesAsync(cancellationToken),
            MqttGatewayBase mqttGateway => mqttGateway.DiscoverDevicesAsync(cancellationToken),
            _ => throw new InvalidOperationException($"Unsupported gateway implementation '{gateway.GetType().FullName}'."),
        };
}
```

### `LeakNotifier.cs`

```csharp
using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using MiHomeLib.Devices;

namespace MiHomeWorkerService;

public sealed class LeakNotifier : BackgroundService
{
    private readonly GatewayRegistry _registry;
    private readonly ILogger<LeakNotifier> _logger;

    public LeakNotifier(GatewayRegistry registry, ILogger<LeakNotifier> logger)
    {
        _registry = registry;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _registry.OnDeviceEventAsync += HandleDeviceEventAsync;
        try { await Task.Delay(Timeout.Infinite, stoppingToken).ConfigureAwait(false); }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested) { }
        finally { _registry.OnDeviceEventAsync -= HandleDeviceEventAsync; }
    }

    private Task HandleDeviceEventAsync(string gateway, DeviceEvent deviceEvent)
    {
        if (deviceEvent.Device is AqaraWaterLeakSensor sensor &&
            deviceEvent.EventName == nameof(AqaraWaterLeakSensor.OnMoistureChangeAsync) &&
            sensor.Moisture)
        {
            _logger.LogWarning("Water leak detected by {DeviceId} on gateway {Gateway}", sensor.DeviceId, gateway);
        }
        else if (deviceEvent.EventName == nameof(GatewaySubDeviceBase.OnAvailabilityChangedAsync) &&
                 deviceEvent.Arguments.LastOrDefault() is false)
        {
            _logger.LogWarning("Device {DeviceId} is unavailable on gateway {Gateway}",
                deviceEvent.Device.DeviceId, gateway);
        }

        // Replace the log call with your notification (Telegram, e-mail, MQTT).
        return Task.CompletedTask;
    }
}
```

### `Program.cs`

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using MiHomeWorkerService;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<MiHomeOptions>(builder.Configuration.GetSection("MiHome"));
builder.Services.AddSingleton<GatewayRegistry>();
builder.Services.AddHostedService<GatewayHostedService>();
builder.Services.AddHostedService<LeakNotifier>();
builder.Build().Run();
```

## Using gateways from other services

Inject `GatewayRegistry` into a hosted service or ASP.NET Core controller. The gateway exposes discovered devices by ID; use a capability interface when operating a device:

```csharp
var gateway = registry.GetMqttGateway("hub");
var plug = gateway.GetDeviceById<XiaomiMiSmartPowerPlugCN>("lumi.158d000000001234");
if (plug is ISwitchable switchable)
    await switchable.TurnOnAsync();
```

## Shutdown

The host calls `StopAsync` on its hosted services during shutdown. The sample cancels in-progress discovery and calls `DisposeAsync` on every registered gateway. Awaiting asynchronous disposal lets gateway background loops stop and lets already-running event handlers return before the process exits.

## Full sample

The complete buildable sample is in [`samples/MiHomeWorkerService`](https://github.com/sergey-brutsky/mi-home/tree/master/samples/MiHomeWorkerService).
