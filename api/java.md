# Java

The Java binding calls the C ABI through the Foreign Function & Memory API, so it
needs JDK 22 or later. Construct a `TimeMachine`
and drive it with `command(json) -> json`.

```xml
<!-- Maven Central -->
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-timemachine</artifactId>
  <version>0.2.3</version>
</dependency>
```

```java
import org.wickra.timemachine.TimeMachine;

String record = """
    {"ts":10,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade",\
    "symbol":{"base":"BTC","quote":"USDT"},"price":"100","quantity":"1",\
    "aggressor":"Buy","timestamp":10}}""";

try (TimeMachine tm = new TimeMachine("{}")) {
    // "data" is a string of JSON lines, so the quotes of the records are escaped.
    tm.command("{\"cmd\":\"load\",\"data\":\"" + record.replace("\"", "\\\"") + "\"}");
    String snapshot = tm.command("{\"cmd\":\"seek\",\"ts\":10}");
    System.out.println(snapshot);
}
```

## More

- [central.sonatype.com/artifact/org.wickra/wickra-timemachine](https://central.sonatype.com/artifact/org.wickra/wickra-timemachine)
- [Source & examples](https://github.com/wickra-lib/wickra-timemachine/tree/main/examples/java)
