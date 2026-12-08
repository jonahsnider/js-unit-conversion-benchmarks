# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Tue, 08 Dec 2026 23:24:42 GMT with Node.js v26.14.0 (V8 v14.6.202.34-node.58) on runnervm5g69j (Linux-x64 AMD EPYC 9V74 80-Core Processor)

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
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `101`ns (253%)        | `111`ns (278%)                 | `9,900,990`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `130`ns (325%)        | `141`ns (353%)                 | `7,692,308`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `130`ns (325%)        | `131`ns (328%)                 | `7,692,308`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `181`ns (453%)        | `191`ns (478%)                 | `5,524,862`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `291`ns (728%)        | `301`ns (753%)                 | `3,436,426`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `381`ns (953%)        | `391`ns (978%)                 | `2,624,672`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `431`ns (1,078%)      | `451`ns (1,128%)               | `2,320,186`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `882`ns (2,205%)      | `952`ns (2,380%)               | `1,133,787`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,452`ns (3,630%)    | `1,522`ns (3,805%)             | `688,705`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `291`ns (100%)        | `311`ns (107%)                 | `3,436,426`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `942`ns (324%)        | `1,032`ns (355%)               | `1,061,571`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `15,295`ns (5,256%)   | `15,639`ns (5,374%)            | `65,381`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `60`ns (100%)         | `60`ns (100%)                  | `16,666,667`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `120`ns (200%)        | `130`ns (217%)                 | `8,333,333`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `120`ns (200%)        | `121`ns (202%)                 | `8,333,333`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `130`ns (217%)        | `140`ns (233%)                 | `7,692,308`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `180`ns (300%)        | `190`ns (317%)                 | `5,555,556`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `391`ns (652%)        | `401`ns (668%)                 | `2,557,545`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,582`ns (2,637%)    | `1,652`ns (2,753%)             | `632,111`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `110`ns (275%)        | `110`ns (275%)                 | `9,090,909`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (300%)        | `130`ns (325%)                 | `8,333,333`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `120`ns (300%)        | `130`ns (325%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `421`ns (1,053%)      | `531`ns (1,328%)               | `2,375,297`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `961`ns (2,403%)      | `972`ns (2,430%)               | `1,040,583`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,233`ns (5,583%)    | `2,295`ns (5,738%)             | `447,828`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `171`ns (100%)        | `181`ns (106%)                 | `5,847,953`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `191`ns (112%)        | `201`ns (118%)                 | `5,235,602`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `260`ns (152%)        | `271`ns (158%)                 | `3,846,154`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `80`ns (200%)         | `140`ns (350%)                 | `12,500,000`/sec      |

<!-- endblock(results) -->
