# C\#

The .NET binding wraps the C ABI. Construct a `TimeMachine` and drive it with
`Command(json) -> json`.

```bash
dotnet add package Wickra.TimeMachine
```

```csharp
using System.Text.Json;
using Wickra.TimeMachine;

// One JSON record a line; "data" takes the lines as a string.
var records = """
{"ts":10,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade","symbol":{"base":"BTC","quote":"USDT"},"price":"100","quantity":"1","aggressor":"Buy","timestamp":10}}
{"ts":20,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade","symbol":{"base":"BTC","quote":"USDT"},"price":"110","quantity":"2","aggressor":"Sell","timestamp":20}}
""";

using var tm = new TimeMachine("{}");
tm.Command(JsonSerializer.Serialize(new { cmd = "load", data = records }));
var snapshot = tm.Command("""{"cmd":"seek","ts":20}""");
Console.WriteLine(snapshot);
```

## More

- [nuget.org/packages/Wickra.TimeMachine](https://www.nuget.org/packages/Wickra.TimeMachine)
- [Source & examples](https://github.com/wickra-lib/wickra-timemachine/tree/main/examples/csharp)
