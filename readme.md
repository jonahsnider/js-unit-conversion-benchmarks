# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Mon, 28 Dec 2026 16:19:46 GMT with Node.js v26.15.1 (V8 v14.6.202.34-node.59) on runnervmee2he (Linux-x64 AMD EPYC 9V45 96-Core Processor)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `30`ns (100%)         | `40`ns (133%)                  | `33,333,333`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `80`ns (267%)         | `90`ns (300%)                  | `12,500,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `90`ns (300%)         | `110`ns (367%)                 | `11,111,111`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `100`ns (333%)        | `101`ns (337%)                 | `10,000,000`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `160`ns (533%)        | `161`ns (537%)                 | `6,250,000`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `220`ns (733%)        | `221`ns (737%)                 | `4,545,455`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `280`ns (933%)        | `290`ns (967%)                 | `3,571,429`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `280`ns (933%)        | `290`ns (967%)                 | `3,571,429`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `611`ns (2,037%)      | `621`ns (2,070%)               | `1,636,661`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,142`ns (3,807%)    | `1,182`ns (3,940%)             | `875,657`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `211`ns (100%)        | `230`ns (109%)                 | `4,739,336`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `721`ns (342%)        | `821`ns (389%)                 | `1,386,963`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `10,543`ns (4,997%)   | `10,759`ns (5,099%)            | `94,850`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `50`ns (100%)         | `50`ns (100%)                  | `20,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `80`ns (160%)         | `81`ns (162%)                  | `12,500,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `90`ns (180%)         | `90`ns (180%)                  | `11,111,111`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `100`ns (200%)        | `110`ns (220%)                 | `10,000,000`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `160`ns (320%)        | `171`ns (342%)                 | `6,250,000`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `290`ns (580%)        | `300`ns (600%)                 | `3,448,276`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,232`ns (2,464%)    | `1,252`ns (2,504%)             | `811,688`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `30`ns (100%)         | `40`ns (133%)                  | `33,333,333`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `81`ns (270%)         | `90`ns (300%)                  | `12,345,679`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `100`ns (333%)        | `110`ns (367%)                 | `10,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `100`ns (333%)        | `101`ns (337%)                 | `10,000,000`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `311`ns (1,037%)      | `361`ns (1,203%)               | `3,215,434`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `681`ns (2,270%)      | `691`ns (2,303%)               | `1,468,429`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,743`ns (5,810%)    | `1,763`ns (5,877%)             | `573,723`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `130`ns (100%)        | `131`ns (101%)                 | `7,692,308`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `160`ns (123%)        | `161`ns (124%)                 | `6,250,000`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `190`ns (146%)        | `200`ns (154%)                 | `5,263,158`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `70`ns (175%)         | `110`ns (275%)                 | `14,285,714`/sec      |

<!-- endblock(results) -->
