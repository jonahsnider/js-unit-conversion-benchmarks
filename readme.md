# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Wed, 02 Dec 2026 07:18:47 GMT with Node.js v26.14.0 (V8 v14.6.202.34-node.58) on ip-10-0-128-184 (Linux-x64 Intel(R) Xeon(R) 6975P-C)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `42`ns (100%)         | `43`ns (102%)                  | `23,809,524`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `102`ns (243%)        | `104`ns (248%)                 | `9,803,922`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `106`ns (252%)        | `117`ns (279%)                 | `9,433,962`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `142`ns (338%)        | `146`ns (348%)                 | `7,042,254`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `158`ns (376%)        | `170`ns (405%)                 | `6,329,114`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `259`ns (617%)        | `265`ns (631%)                 | `3,861,004`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `347`ns (826%)        | `354`ns (843%)                 | `2,881,844`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `378`ns (900%)        | `396`ns (943%)                 | `2,645,503`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `762`ns (1,814%)      | `778`ns (1,852%)               | `1,312,336`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,137`ns (2,707%)    | `1,168`ns (2,781%)             | `879,507`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `252`ns (100%)        | `269`ns (107%)                 | `3,968,254`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `710`ns (282%)        | `751`ns (298%)                 | `1,408,451`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `13,319`ns (5,285%)   | `13,559`ns (5,381%)            | `75,081`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `58`ns (100%)         | `61`ns (105%)                  | `17,241,379`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `85`ns (147%)         | `88`ns (152%)                  | `11,764,706`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `86`ns (148%)         | `100`ns (172%)                 | `11,627,907`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `119`ns (205%)        | `125`ns (216%)                 | `8,403,361`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `143`ns (247%)        | `149`ns (257%)                 | `6,993,007`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `345`ns (595%)        | `355`ns (612%)                 | `2,898,551`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,221`ns (2,105%)    | `1,248`ns (2,152%)             | `819,001`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `39`ns (100%)         | `40`ns (103%)                  | `25,641,026`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `99`ns (254%)         | `115`ns (295%)                 | `10,101,010`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `104`ns (267%)        | `108`ns (277%)                 | `9,615,385`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `112`ns (287%)        | `117`ns (300%)                 | `8,928,571`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `362`ns (928%)        | `379`ns (972%)                 | `2,762,431`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `856`ns (2,195%)      | `870`ns (2,231%)               | `1,168,224`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,661`ns (4,259%)    | `1,694`ns (4,344%)             | `602,047`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `118`ns (100%)        | `121`ns (103%)                 | `8,474,576`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `140`ns (119%)        | `143`ns (121%)                 | `7,142,857`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `173`ns (147%)        | `188`ns (159%)                 | `5,780,347`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `41`ns (100%)         | `42`ns (102%)                  | `24,390,244`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `77`ns (188%)         | `128`ns (312%)                 | `12,987,013`/sec      |

<!-- endblock(results) -->
