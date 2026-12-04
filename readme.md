# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Fri, 04 Dec 2026 11:01:22 GMT with Node.js v26.14.0 (V8 v14.6.202.34-node.58) on runnervm5g69j (Linux-x64 INTEL(R) XEON(R) PLATINUM 8573C)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `46`ns (100%)         | `48`ns (104%)                  | `21,739,130`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `111`ns (241%)        | `139`ns (302%)                 | `9,009,009`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `119`ns (259%)        | `124`ns (270%)                 | `8,403,361`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `137`ns (298%)        | `141`ns (307%)                 | `7,299,270`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `201`ns (437%)        | `220`ns (478%)                 | `4,975,124`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `333`ns (724%)        | `342`ns (743%)                 | `3,003,003`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `453`ns (985%)        | `476`ns (1,035%)               | `2,207,506`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `474`ns (1,030%)      | `487`ns (1,059%)               | `2,109,705`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `945`ns (2,054%)      | `984`ns (2,139%)               | `1,058,201`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,563`ns (3,398%)    | `1,610`ns (3,500%)             | `639,795`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `348`ns (100%)        | `382`ns (110%)                 | `2,873,563`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `1,042`ns (299%)      | `1,171`ns (336%)               | `959,693`/sec         |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `18,015`ns (5,177%)   | `18,495`ns (5,315%)            | `55,509`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `71`ns (100%)         | `74`ns (104%)                  | `14,084,507`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `108`ns (152%)        | `113`ns (159%)                 | `9,259,259`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `109`ns (154%)        | `115`ns (162%)                 | `9,174,312`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `138`ns (194%)        | `144`ns (203%)                 | `7,246,377`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `184`ns (259%)        | `197`ns (277%)                 | `5,434,783`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `469`ns (661%)        | `480`ns (676%)                 | `2,132,196`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,604`ns (2,259%)    | `1,638`ns (2,307%)             | `623,441`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `44`ns (100%)         | `46`ns (105%)                  | `22,727,273`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `129`ns (293%)        | `145`ns (330%)                 | `7,751,938`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `131`ns (298%)        | `136`ns (309%)                 | `7,633,588`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `149`ns (339%)        | `155`ns (352%)                 | `6,711,409`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `456`ns (1,036%)      | `492`ns (1,118%)               | `2,192,982`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `1,164`ns (2,645%)    | `1,184`ns (2,691%)             | `859,107`/sec         |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,235`ns (5,080%)    | `2,283`ns (5,189%)             | `447,427`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `164`ns (100%)        | `172`ns (105%)                 | `6,097,561`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `197`ns (120%)        | `202`ns (123%)                 | `5,076,142`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `242`ns (148%)        | `252`ns (154%)                 | `4,132,231`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `47`ns (100%)         | `50`ns (106%)                  | `21,276,596`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `111`ns (236%)        | `177`ns (377%)                 | `9,009,009`/sec       |

<!-- endblock(results) -->
