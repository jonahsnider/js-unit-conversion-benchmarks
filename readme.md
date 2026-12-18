# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Fri, 18 Dec 2026 11:54:43 GMT with Node.js v26.15.0 (V8 v14.6.202.34-node.58) on ip-10-0-134-99 (Linux-x64 Intel(R) Xeon(R) 6975P-C)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `41`ns (102%)                  | `25,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `98`ns (245%)         | `101`ns (253%)                 | `10,204,082`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `115`ns (288%)        | `124`ns (310%)                 | `8,695,652`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `123`ns (308%)        | `126`ns (315%)                 | `8,130,081`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `158`ns (395%)        | `165`ns (413%)                 | `6,329,114`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `260`ns (650%)        | `266`ns (665%)                 | `3,846,154`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `314`ns (785%)        | `333`ns (832%)                 | `3,184,713`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `358`ns (895%)        | `366`ns (915%)                 | `2,793,296`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `707`ns (1,768%)      | `725`ns (1,813%)               | `1,414,427`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,125`ns (2,813%)    | `1,158`ns (2,895%)             | `888,889`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `258`ns (100%)        | `275`ns (107%)                 | `3,875,969`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `773`ns (300%)        | `834`ns (323%)                 | `1,293,661`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `13,399`ns (5,193%)   | `13,655`ns (5,293%)            | `74,632`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `57`ns (100%)         | `59`ns (104%)                  | `17,543,860`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `94`ns (165%)         | `112`ns (196%)                 | `10,638,298`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `95`ns (167%)         | `98`ns (172%)                  | `10,526,316`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `125`ns (219%)        | `131`ns (230%)                 | `8,000,000`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `152`ns (267%)        | `165`ns (289%)                 | `6,578,947`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `353`ns (619%)        | `362`ns (635%)                 | `2,832,861`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,202`ns (2,109%)    | `1,238`ns (2,172%)             | `831,947`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `41`ns (100%)         | `42`ns (102%)                  | `24,390,244`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `104`ns (254%)        | `109`ns (266%)                 | `9,615,385`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `110`ns (268%)        | `115`ns (280%)                 | `9,090,909`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `114`ns (278%)        | `122`ns (298%)                 | `8,771,930`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `353`ns (861%)        | `374`ns (912%)                 | `2,832,861`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `846`ns (2,063%)      | `860`ns (2,098%)               | `1,182,033`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,678`ns (4,093%)    | `1,718`ns (4,190%)             | `595,948`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `117`ns (100%)        | `122`ns (104%)                 | `8,547,009`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `140`ns (120%)        | `143`ns (122%)                 | `7,142,857`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `172`ns (147%)        | `189`ns (162%)                 | `5,813,953`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `42`ns (100%)         | `48`ns (114%)                  | `23,809,524`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `112`ns (267%)        | `133`ns (317%)                 | `8,928,571`/sec       |

<!-- endblock(results) -->
