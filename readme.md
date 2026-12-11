# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Fri, 11 Dec 2026 03:29:06 GMT with Node.js v26.15.0 (V8 v14.6.202.34-node.58) on runnervm5g69j (Linux-x64 AMD EPYC 9V45 96-Core Processor)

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
| [convert](https://npmjs.com/package/convert) (fast)                | `91`ns (228%)         | `120`ns (300%)                 | `10,989,011`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `100`ns (250%)        | `110`ns (275%)                 | `10,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `110`ns (275%)        | `111`ns (278%)                 | `9,090,909`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `180`ns (450%)        | `190`ns (475%)                 | `5,555,556`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `260`ns (650%)        | `280`ns (700%)                 | `3,846,154`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `301`ns (753%)        | `311`ns (778%)                 | `3,322,259`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `321`ns (803%)        | `340`ns (850%)                 | `3,115,265`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `681`ns (1,702%)      | `691`ns (1,727%)               | `1,468,429`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,272`ns (3,180%)    | `1,292`ns (3,230%)             | `786,164`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `240`ns (100%)        | `260`ns (108%)                 | `4,166,667`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `741`ns (309%)        | `831`ns (346%)                 | `1,349,528`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `11,647`ns (4,853%)   | `11,919`ns (4,966%)            | `85,859`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `50`ns (100%)         | `60`ns (120%)                  | `20,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `81`ns (162%)         | `90`ns (180%)                  | `12,345,679`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `90`ns (180%)         | `90`ns (180%)                  | `11,111,111`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `130`ns (260%)        | `140`ns (280%)                 | `7,692,308`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `181`ns (362%)        | `200`ns (400%)                 | `5,524,862`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `320`ns (640%)        | `321`ns (642%)                 | `3,125,000`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,382`ns (2,764%)    | `1,402`ns (2,804%)             | `723,589`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `90`ns (225%)         | `100`ns (250%)                 | `11,111,111`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `110`ns (275%)        | `111`ns (278%)                 | `9,090,909`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `110`ns (275%)        | `111`ns (278%)                 | `9,090,909`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `351`ns (878%)        | `371`ns (928%)                 | `2,849,003`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `732`ns (1,830%)      | `742`ns (1,855%)               | `1,366,120`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,903`ns (4,758%)    | `1,933`ns (4,833%)             | `525,486`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `150`ns (100%)        | `210`ns (140%)                 | `6,666,667`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `170`ns (113%)        | `250`ns (167%)                 | `5,882,353`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `201`ns (134%)        | `300`ns (200%)                 | `4,975,124`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `70`ns (175%)         | `110`ns (275%)                 | `14,285,714`/sec      |

<!-- endblock(results) -->
