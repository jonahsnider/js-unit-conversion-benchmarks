# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Fri, 25 Dec 2026 10:15:18 GMT with Node.js v26.15.1 (V8 v14.6.202.34-node.59) on runnervmee2he (Linux-x64 AMD EPYC 9V74 80-Core Processor)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `100`ns (250%)        | `110`ns (275%)                 | `10,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `120`ns (300%)        | `121`ns (303%)                 | `8,333,333`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `150`ns (375%)        | `160`ns (400%)                 | `6,666,667`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `181`ns (453%)        | `190`ns (475%)                 | `5,524,862`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `291`ns (728%)        | `310`ns (775%)                 | `3,436,426`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `391`ns (978%)        | `401`ns (1,003%)               | `2,557,545`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `430`ns (1,075%)      | `461`ns (1,153%)               | `2,325,581`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `871`ns (2,178%)      | `932`ns (2,330%)               | `1,148,106`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,442`ns (3,605%)    | `1,492`ns (3,730%)             | `693,481`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `311`ns (100%)        | `341`ns (110%)                 | `3,215,434`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `1,021`ns (328%)      | `1,102`ns (354%)               | `979,432`/sec         |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `15,319`ns (4,926%)   | `15,679`ns (5,041%)            | `65,278`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `50`ns (100%)         | `60`ns (120%)                  | `20,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `110`ns (220%)        | `111`ns (222%)                 | `9,090,909`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `110`ns (220%)        | `110`ns (220%)                 | `9,090,909`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (240%)        | `121`ns (242%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `191`ns (382%)        | `201`ns (402%)                 | `5,235,602`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `401`ns (802%)        | `411`ns (822%)                 | `2,493,766`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,602`ns (3,204%)    | `1,652`ns (3,304%)             | `624,220`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `110`ns (275%)        | `110`ns (275%)                 | `9,090,909`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (300%)        | `130`ns (325%)                 | `8,333,333`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `120`ns (300%)        | `121`ns (303%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `391`ns (978%)        | `481`ns (1,203%)               | `2,557,545`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `952`ns (2,380%)      | `971`ns (2,428%)               | `1,050,420`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,253`ns (5,633%)    | `2,315`ns (5,788%)             | `443,853`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `160`ns (100%)        | `171`ns (107%)                 | `6,250,000`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `181`ns (113%)        | `191`ns (119%)                 | `5,524,862`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `231`ns (144%)        | `250`ns (156%)                 | `4,329,004`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `90`ns (225%)         | `150`ns (375%)                 | `11,111,111`/sec      |

<!-- endblock(results) -->
