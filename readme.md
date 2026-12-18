# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Fri, 18 Dec 2026 10:21:04 GMT with Node.js v26.15.0 (V8 v14.6.202.34-node.58) on runnervmee2he (Linux-x64 AMD EPYC 9V45 96-Core Processor)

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
| [convert](https://npmjs.com/package/convert) (fast)                | `80`ns (267%)         | `110`ns (367%)                 | `12,500,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `90`ns (300%)         | `91`ns (303%)                  | `11,111,111`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `100`ns (333%)        | `101`ns (337%)                 | `10,000,000`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `161`ns (537%)        | `170`ns (567%)                 | `6,211,180`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `230`ns (767%)        | `240`ns (800%)                 | `4,347,826`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `280`ns (933%)        | `281`ns (937%)                 | `3,571,429`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `320`ns (1,067%)      | `341`ns (1,137%)               | `3,125,000`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `621`ns (2,070%)      | `691`ns (2,303%)               | `1,610,306`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,162`ns (3,873%)    | `1,192`ns (3,973%)             | `860,585`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `210`ns (100%)        | `221`ns (105%)                 | `4,761,905`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `691`ns (329%)        | `782`ns (372%)                 | `1,447,178`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `10,863`ns (5,173%)   | `11,071`ns (5,272%)            | `92,056`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `41`ns (100%)         | `50`ns (122%)                  | `24,390,244`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `80`ns (195%)         | `91`ns (222%)                  | `12,500,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `90`ns (220%)         | `100`ns (244%)                 | `11,111,111`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (293%)        | `130`ns (317%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `160`ns (390%)        | `170`ns (415%)                 | `6,250,000`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `301`ns (734%)        | `311`ns (759%)                 | `3,322,259`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,252`ns (3,054%)    | `1,302`ns (3,176%)             | `798,722`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `30`ns (100%)         | `40`ns (133%)                  | `33,333,333`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `90`ns (300%)         | `100`ns (333%)                 | `11,111,111`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `100`ns (333%)        | `110`ns (367%)                 | `10,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `100`ns (333%)        | `101`ns (337%)                 | `10,000,000`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `311`ns (1,037%)      | `401`ns (1,337%)               | `3,215,434`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `681`ns (2,270%)      | `691`ns (2,303%)               | `1,468,429`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,752`ns (5,840%)    | `1,783`ns (5,943%)             | `570,776`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `130`ns (100%)        | `140`ns (108%)                 | `7,692,308`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `150`ns (115%)        | `160`ns (123%)                 | `6,666,667`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `181`ns (139%)        | `200`ns (154%)                 | `5,524,862`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `70`ns (175%)         | `110`ns (275%)                 | `14,285,714`/sec      |

<!-- endblock(results) -->
