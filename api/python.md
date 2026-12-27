# Python

The Python package is a native extension over the Rust core. Construct a `TimeMachine`,
`load` recorded records, then `seek` — all over `command(json) -> json`.

```bash
pip install wickra-timemachine
```

```python
import json
from wickra_timemachine import TimeMachine

tm = TimeMachine("{}")

records = "\n".join([
    '{"ts":10,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade","symbol":{"base":"BTC","quote":"USDT"},"price":"100","quantity":"1","aggressor":"Buy","timestamp":10}}',
    '{"ts":20,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade","symbol":{"base":"BTC","quote":"USDT"},"price":"110","quantity":"2","aggressor":"Sell","timestamp":20}}',
])
tm.command(json.dumps({"cmd": "load", "data": records}))

snapshot = json.loads(tm.command(json.dumps({"cmd": "seek", "ts": 20})))
print(snapshot)  # reconstructed at ts=20
```

## More

- [pypi.org/project/wickra-timemachine](https://pypi.org/project/wickra-timemachine/)
- [Source & examples](https://github.com/wickra-lib/wickra-timemachine/tree/main/examples/python)
