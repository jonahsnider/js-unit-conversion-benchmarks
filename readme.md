# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Wed, 30 Dec 2026 16:19:38 GMT with Node.js v26.15.1 (V8 v14.6.202.34-node.59) on runnervmee2he (Linux-x64 AMD EPYC 9V45 96-Core Processor)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `30`ns (100%)         | `30`ns (100%)                  | `33,333,333`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `80`ns (267%)         | `91`ns (303%)                  | `12,500,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `80`ns (267%)         | `80`ns (267%)                  | `12,500,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `81`ns (270%)         | `90`ns (300%)                  | `12,345,679`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `141`ns (470%)        | `150`ns (500%)                 | `7,092,199`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `220`ns (733%)        | `221`ns (737%)                 | `4,545,455`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `260`ns (867%)        | `261`ns (870%)                 | `3,846,154`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `281`ns (937%)        | `290`ns (967%)                 | `3,558,719`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `561`ns (1,870%)      | `571`ns (1,903%)               | `1,782,531`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,062`ns (3,540%)    | `1,072`ns (3,573%)             | `941,620`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `190`ns (100%)        | `200`ns (105%)                 | `5,263,158`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `561`ns (295%)        | `611`ns (322%)                 | `1,782,531`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `9,911`ns (5,216%)    | `10,015`ns (5,271%)            | `100,898`/sec         |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `70`ns (175%)         | `80`ns (200%)                  | `14,285,714`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `80`ns (200%)         | `80`ns (200%)                  | `12,500,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `100`ns (250%)        | `101`ns (253%)                 | `10,000,000`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `140`ns (350%)        | `150`ns (375%)                 | `7,142,857`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `270`ns (675%)        | `280`ns (700%)                 | `3,703,704`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,151`ns (2,878%)    | `1,162`ns (2,905%)             | `868,810`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `30`ns (100%)         | `30`ns (100%)                  | `33,333,333`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `80`ns (267%)         | `81`ns (270%)                  | `12,500,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `90`ns (300%)         | `100`ns (333%)                 | `11,111,111`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `90`ns (300%)         | `91`ns (303%)                  | `11,111,111`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `291`ns (970%)        | `301`ns (1,003%)               | `3,436,426`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `641`ns (2,137%)      | `651`ns (2,170%)               | `1,560,062`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,602`ns (5,340%)    | `1,623`ns (5,410%)             | `624,220`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `120`ns (100%)        | `130`ns (108%)                 | `8,333,333`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `140`ns (117%)        | `141`ns (118%)                 | `7,142,857`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `170`ns (142%)        | `190`ns (158%)                 | `5,882,353`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `30`ns (100%)         | `40`ns (133%)                  | `33,333,333`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `60`ns (200%)         | `100`ns (333%)                 | `16,666,667`/sec      |

<!-- endblock(results) -->
