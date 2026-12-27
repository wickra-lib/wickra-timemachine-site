# WASM

The WebAssembly build runs the same Rust core in the browser or any WASM runtime.
Construct a `TimeMachine`, `load` records, then `seek` — over `command(json) -> json`.

```bash
npm install wickra-timemachine-wasm    # a build for bundlers, ready on import
# without a bundler, from the repository: wasm-pack build bindings/wasm --target web
```

```javascript
import { TimeMachine } from 'wickra-timemachine-wasm'

const tm = new TimeMachine('{}')
const records = '{"ts":10,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade","symbol":{"base":"BTC","quote":"USDT"},"price":"100","quantity":"1","aggressor":"Buy","timestamp":10}}'
tm.command(JSON.stringify({ cmd: 'load', data: records }))
const snapshot = JSON.parse(tm.command(JSON.stringify({ cmd: 'seek', ts: 10 })))
console.log(snapshot)
```

Seeking to a given timestamp yields a snapshot byte-identical to the native build.
See the [live demo](https://live.wickra.org) for the Wickra core running in your browser.

## More

- [npmjs.com/package/wickra-timemachine-wasm](https://www.npmjs.com/package/wickra-timemachine-wasm)
- [Source & examples](https://github.com/wickra-lib/wickra-timemachine/tree/main/bindings/wasm)
