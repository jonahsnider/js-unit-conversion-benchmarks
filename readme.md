# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Wed, 09 Dec 2026 11:15:25 GMT with Node.js v26.15.0 (V8 v14.6.202.34-node.58) on runnervm5g69j (Linux-x64 AMD EPYC 9V74 80-Core Processor)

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
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `110`ns (275%)        | `120`ns (300%)                 | `9,090,909`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (300%)        | `130`ns (325%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `180`ns (450%)        | `181`ns (453%)                 | `5,555,556`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `290`ns (725%)        | `291`ns (728%)                 | `3,448,276`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `390`ns (975%)        | `391`ns (978%)                 | `2,564,103`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `440`ns (1,100%)      | `450`ns (1,125%)               | `2,272,727`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `881`ns (2,203%)      | `892`ns (2,230%)               | `1,135,074`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,492`ns (3,730%)    | `1,512`ns (3,780%)             | `670,241`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `300`ns (100%)        | `320`ns (107%)                 | `3,333,333`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `961`ns (320%)        | `1,042`ns (347%)               | `1,040,583`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `15,407`ns (5,136%)   | `15,687`ns (5,229%)            | `64,906`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `60`ns (100%)         | `60`ns (100%)                  | `16,666,667`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `110`ns (183%)        | `110`ns (183%)                 | `9,090,909`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `120`ns (200%)        | `130`ns (217%)                 | `8,333,333`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `130`ns (217%)        | `130`ns (217%)                 | `7,692,308`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `181`ns (302%)        | `191`ns (318%)                 | `5,524,862`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `391`ns (652%)        | `401`ns (668%)                 | `2,557,545`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,583`ns (2,638%)    | `1,612`ns (2,687%)             | `631,712`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `110`ns (275%)        | `120`ns (300%)                 | `9,090,909`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (300%)        | `121`ns (303%)                 | `8,333,333`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `120`ns (300%)        | `121`ns (303%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `391`ns (978%)        | `411`ns (1,028%)               | `2,557,545`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `961`ns (2,403%)      | `972`ns (2,430%)               | `1,040,583`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,283`ns (5,708%)    | `2,305`ns (5,763%)             | `438,020`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `170`ns (100%)        | `180`ns (106%)                 | `5,882,353`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `191`ns (112%)        | `201`ns (118%)                 | `5,235,602`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `241`ns (142%)        | `251`ns (148%)                 | `4,149,378`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `80`ns (200%)         | `130`ns (325%)                 | `12,500,000`/sec      |

<!-- endblock(results) -->
