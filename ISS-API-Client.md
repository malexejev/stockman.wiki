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
Benchmark                                  Mode  Cnt  Score   Error  Units
ISSAccessSpeedBenchmark.testBondsListCsv   avgt   20  0.475 ± 0.073   s/op
ISSAccessSpeedBenchmark.testBondsListHtml  avgt   20  0.708 ± 0.062   s/op
ISSAccessSpeedBenchmark.testBondsListJson  avgt   20  0.602 ± 0.029   s/op
ISSAccessSpeedBenchmark.testBondsListXml   avgt   20  0.733 ± 0.050   s/op
ISSAccessSpeedBenchmark.testIndexCsv       avgt   20  0.098 ± 0.015   s/op
ISSAccessSpeedBenchmark.testIndexHtml      avgt   20  0.122 ± 0.019   s/op
ISSAccessSpeedBenchmark.testIndexJson      avgt   20  0.105 ± 0.016   s/op
ISSAccessSpeedBenchmark.testIndexXml       avgt   20  0.141 ± 0.021   s/op
```

## Server-side caching issues

If request time is short enough (for example, below is data for `https://iss.moex.com/iss/index.json` which takes ~70 ms) we can observe caching behavior on MOEX server side. No reason to poll such method[s] faster than each second or so.

Still need to verify with other methods and invoking long methods from multiple threads. Will add more tests when actually implementing client service.

```
01:55:16.152 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 773 ms
01:55:16.238 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 80 ms
01:55:16.314 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 75 ms
01:55:16.386 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 72 ms
01:55:16.453 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 66 ms
01:55:16.510 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 56 ms
01:55:16.567 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 57 ms
01:55:16.630 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 63 ms
01:55:16.687 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 57 ms
01:55:16.741 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 54 ms
01:55:16.795 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 54 ms
01:55:16.861 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 66 ms
01:55:16.921 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 60 ms
01:55:16.975 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 54 ms
01:55:17.319 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 344 ms
01:55:17.373 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 53 ms
01:55:17.423 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 50 ms
01:55:17.470 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 47 ms
01:55:17.519 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 49 ms
01:55:17.570 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 51 ms
01:55:17.623 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 53 ms
01:55:17.670 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 47 ms
01:55:17.720 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 50 ms
01:55:17.770 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 50 ms
01:55:17.829 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 59 ms
01:55:17.881 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 52 ms
01:55:17.926 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 45 ms
01:55:17.976 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 50 ms
01:55:18.254 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 277 ms
01:55:18.305 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 51 ms
01:55:18.353 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 48 ms
01:55:18.402 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 49 ms
01:55:18.451 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 49 ms
01:55:18.499 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 48 ms
01:55:18.550 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 50 ms
01:55:18.608 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 58 ms
01:55:18.652 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 43 ms
01:55:18.701 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 49 ms
01:55:18.751 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 50 ms
01:55:18.806 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 54 ms
01:55:18.854 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 48 ms
01:55:18.906 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 52 ms
01:55:18.955 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 49 ms
01:55:19.017 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 62 ms
01:55:19.485 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 468 ms
01:55:19.530 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 44 ms
01:55:19.577 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 47 ms
01:55:19.625 [main] INFO io.stockman.ISSAccessSpeedBenchmark - Elapsed: 48 ms
```

## HTTP Client Library
Decided to go with new `jdk.incubator.http.HttpClient` from Java 10. It adds some PITA when configuring in Maven, but does not bring unnecessary dependencies and will be easier to configure in Java 11+, when it comes out of incubation.

Supports sync and async HTTP calls and HTTP 2.0. Good enough to use now.
