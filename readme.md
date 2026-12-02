# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Wed, 02 Dec 2026 12:15:12 GMT with Node.js v26.14.0 (V8 v14.6.202.34-node.58) on runnervm3lb7s (Linux-x64 INTEL(R) XEON(R) PLATINUM 8573C)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `48`ns (100%)         | `49`ns (102%)                  | `20,833,333`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `130`ns (271%)        | `135`ns (281%)                 | `7,692,308`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `132`ns (275%)        | `148`ns (308%)                 | `7,575,758`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `163`ns (340%)        | `169`ns (352%)                 | `6,134,969`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `209`ns (435%)        | `241`ns (502%)                 | `4,784,689`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `344`ns (717%)        | `353`ns (735%)                 | `2,906,977`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `464`ns (967%)        | `515`ns (1,073%)               | `2,155,172`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `469`ns (977%)        | `491`ns (1,023%)               | `2,132,196`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `999`ns (2,081%)      | `1,109`ns (2,310%)             | `1,001,001`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,607`ns (3,348%)    | `1,673`ns (3,485%)             | `622,278`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `325`ns (100%)        | `347`ns (107%)                 | `3,076,923`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `1,032`ns (318%)      | `1,150`ns (354%)               | `968,992`/sec         |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `18,255`ns (5,617%)   | `18,815`ns (5,789%)            | `54,780`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `69`ns (100%)         | `71`ns (103%)                  | `14,492,754`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `111`ns (161%)        | `129`ns (187%)                 | `9,009,009`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `115`ns (167%)        | `121`ns (175%)                 | `8,695,652`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `127`ns (184%)        | `134`ns (194%)                 | `7,874,016`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `192`ns (278%)        | `217`ns (314%)                 | `5,208,333`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `489`ns (709%)        | `501`ns (726%)                 | `2,044,990`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,726`ns (2,501%)    | `1,820`ns (2,638%)             | `579,374`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `45`ns (100%)         | `46`ns (102%)                  | `22,222,222`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (267%)        | `146`ns (324%)                 | `8,333,333`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `137`ns (304%)        | `142`ns (316%)                 | `7,299,270`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `145`ns (322%)        | `152`ns (338%)                 | `6,896,552`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `478`ns (1,062%)      | `550`ns (1,222%)               | `2,092,050`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `1,178`ns (2,618%)    | `1,200`ns (2,667%)             | `848,896`/sec         |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,327`ns (5,171%)    | `2,395`ns (5,322%)             | `429,738`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `173`ns (100%)        | `210`ns (121%)                 | `5,780,347`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `203`ns (117%)        | `217`ns (125%)                 | `4,926,108`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `254`ns (147%)        | `283`ns (164%)                 | `3,937,008`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `51`ns (100%)         | `69`ns (135%)                  | `19,607,843`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `128`ns (251%)        | `198`ns (388%)                 | `7,812,500`/sec       |

<!-- endblock(results) -->
