# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Thu, 03 Dec 2026 12:24:01 GMT with Node.js v26.14.0 (V8 v14.6.202.34-node.58) on runnervm3lb7s (Linux-x64 AMD EPYC 9V45 96-Core Processor)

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
| [convert](https://npmjs.com/package/convert) (fast)                | `91`ns (228%)         | `130`ns (325%)                 | `10,989,011`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `110`ns (275%)        | `110`ns (275%)                 | `9,090,909`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `110`ns (275%)        | `110`ns (275%)                 | `9,090,909`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `190`ns (475%)        | `191`ns (478%)                 | `5,263,158`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `260`ns (650%)        | `261`ns (653%)                 | `3,846,154`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `321`ns (803%)        | `330`ns (825%)                 | `3,115,265`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `341`ns (853%)        | `371`ns (928%)                 | `2,932,551`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `751`ns (1,877%)      | `821`ns (2,053%)               | `1,331,558`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,301`ns (3,253%)    | `1,332`ns (3,330%)             | `768,640`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `231`ns (100%)        | `251`ns (109%)                 | `4,329,004`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `851`ns (368%)        | `951`ns (412%)                 | `1,175,088`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `12,383`ns (5,361%)   | `12,679`ns (5,489%)            | `80,756`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `50`ns (100%)         | `50`ns (100%)                  | `20,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `90`ns (180%)         | `101`ns (202%)                 | `11,111,111`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `100`ns (200%)        | `101`ns (202%)                 | `10,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `130`ns (260%)        | `131`ns (262%)                 | `7,692,308`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `190`ns (380%)        | `200`ns (400%)                 | `5,263,158`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `331`ns (662%)        | `341`ns (682%)                 | `3,021,148`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,422`ns (2,844%)    | `1,452`ns (2,904%)             | `703,235`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `101`ns (253%)        | `110`ns (275%)                 | `9,900,990`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `101`ns (253%)        | `110`ns (275%)                 | `9,900,990`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (300%)        | `121`ns (303%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `381`ns (953%)        | `481`ns (1,203%)               | `2,624,672`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `771`ns (1,927%)      | `781`ns (1,952%)               | `1,297,017`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,983`ns (4,958%)    | `2,043`ns (5,108%)             | `504,286`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `150`ns (100%)        | `160`ns (107%)                 | `6,666,667`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `180`ns (120%)        | `181`ns (121%)                 | `5,555,556`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `220`ns (147%)        | `240`ns (160%)                 | `4,545,455`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `70`ns (175%)         | `120`ns (300%)                 | `14,285,714`/sec      |

<!-- endblock(results) -->
