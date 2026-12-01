# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Tue, 01 Dec 2026 01:32:26 GMT with Node.js v26.14.0 (V8 v14.6.202.34-node.58) on runnervm3lb7s (Linux-x64 AMD EPYC 9V45 96-Core Processor)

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
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `90`ns (300%)         | `90`ns (300%)                  | `11,111,111`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `100`ns (333%)        | `100`ns (333%)                 | `10,000,000`/sec      |
| [uom](https://npmjs.com/package/uom) (fast)                        | `160`ns (533%)        | `170`ns (567%)                 | `6,250,000`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `231`ns (770%)        | `240`ns (800%)                 | `4,329,004`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `280`ns (933%)        | `281`ns (937%)                 | `3,571,429`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `301`ns (1,003%)      | `321`ns (1,070%)               | `3,322,259`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `641`ns (2,137%)      | `691`ns (2,303%)               | `1,560,062`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,132`ns (3,773%)    | `1,152`ns (3,840%)             | `883,392`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `211`ns (100%)        | `230`ns (109%)                 | `4,739,336`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `731`ns (346%)        | `821`ns (389%)                 | `1,367,989`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `10,703`ns (5,073%)   | `10,879`ns (5,156%)            | `93,432`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `50`ns (100%)         | `50`ns (100%)                  | `20,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `80`ns (160%)         | `90`ns (180%)                  | `12,500,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `90`ns (180%)         | `100`ns (200%)                 | `11,111,111`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `110`ns (220%)        | `110`ns (220%)                 | `9,090,909`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `150`ns (300%)        | `161`ns (322%)                 | `6,666,667`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `291`ns (582%)        | `301`ns (602%)                 | `3,436,426`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,232`ns (2,464%)    | `1,252`ns (2,504%)             | `811,688`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `30`ns (100%)         | `40`ns (133%)                  | `33,333,333`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `80`ns (267%)         | `80`ns (267%)                  | `12,500,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `90`ns (300%)         | `100`ns (333%)                 | `11,111,111`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `110`ns (367%)        | `120`ns (400%)                 | `9,090,909`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `301`ns (1,003%)      | `311`ns (1,037%)               | `3,322,259`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `681`ns (2,270%)      | `681`ns (2,270%)               | `1,468,429`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,703`ns (5,677%)    | `1,723`ns (5,743%)             | `587,199`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `130`ns (100%)        | `131`ns (101%)                 | `7,692,308`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `150`ns (115%)        | `151`ns (116%)                 | `6,666,667`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `190`ns (146%)        | `191`ns (147%)                 | `5,263,158`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `90`ns (225%)         | `111`ns (278%)                 | `11,111,111`/sec      |

<!-- endblock(results) -->
