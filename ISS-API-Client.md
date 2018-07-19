# ISS API Client development notes

## Choosing best transport
Performance tests in `ISSAccessSpeedBenchmark` showed that CSV is the best choice because of content size and traffic (no XML or HTML tags and JSON attributes, only headers + data + separators).

On average, CSV body is 2-3x smaller than other types:

```
$ ls -lh stockman-moex-iss/src/test/resources/iss/securities/
total 72
-rw-r--r--  1 maksim.alekseev  staff   3.8K Jun 14 16:49 SU26205RMFS3.csv
-rw-r--r--  1 maksim.alekseev  staff    10K Jun 14 16:49 SU26205RMFS3.html
-rw-r--r--  1 maksim.alekseev  staff   7.2K Jun 14 16:49 SU26205RMFS3.json
-rw-r--r--  1 maksim.alekseev  staff    12K Jun 14 16:48 SU26205RMFS3.xml
```

It is also faster to query, although not much:

```
Benchmark                              Mode  Cnt  Score   Error  Units
ISSAccessSpeedBenchmark.testIndexCsv   avgt   15  0.056 ± 0.004   s/op
ISSAccessSpeedBenchmark.testIndexHtml  avgt   15  0.081 ± 0.006   s/op
ISSAccessSpeedBenchmark.testIndexJson  avgt   15  0.069 ± 0.007   s/op
ISSAccessSpeedBenchmark.testIndexXml   avgt   15  0.084 ± 0.005   s/op
```

## Server-side caching issues



## HTTP Client Library
Decided to go with new `jdk.incubator.http.HttpClient` from Java 10. It adds some PITA when configuring in Maven, but does not bring unnecessary dependencies and will be easier to configure in Java 11+, when it comes out of incubation.
