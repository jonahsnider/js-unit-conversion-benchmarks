# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Tue, 15 Dec 2026 23:17:56 GMT with Node.js v26.15.0 (V8 v14.6.202.34-node.58) on runnervm5g69j (Linux-x64 Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `41`ns (100%)         | `42`ns (102%)                  | `24,390,244`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `129`ns (315%)        | `134`ns (327%)                 | `7,751,938`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `132`ns (322%)        | `136`ns (332%)                 | `7,575,758`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `164`ns (400%)        | `188`ns (459%)                 | `6,097,561`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `205`ns (500%)        | `246`ns (600%)                 | `4,878,049`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `364`ns (888%)        | `442`ns (1,078%)               | `2,747,253`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `495`ns (1,207%)      | `515`ns (1,256%)               | `2,020,202`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `512`ns (1,249%)      | `575`ns (1,402%)               | `1,953,125`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `1,055`ns (2,573%)    | `1,202`ns (2,932%)             | `947,867`/sec         |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,868`ns (4,556%)    | `1,971`ns (4,807%)             | `535,332`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `487`ns (100%)        | `506`ns (104%)                 | `2,053,388`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `1,298`ns (267%)      | `1,426`ns (293%)               | `770,416`/sec         |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `21,295`ns (4,373%)   | `21,759`ns (4,468%)            | `46,959`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `68`ns (100%)         | `70`ns (103%)                  | `14,705,882`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `115`ns (169%)        | `121`ns (178%)                 | `8,695,652`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `123`ns (181%)        | `158`ns (232%)                 | `8,130,081`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `183`ns (269%)        | `206`ns (303%)                 | `5,464,481`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `243`ns (357%)        | `261`ns (384%)                 | `4,115,226`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `503`ns (740%)        | `530`ns (779%)                 | `1,988,072`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,053`ns (3,019%)    | `2,291`ns (3,369%)             | `487,092`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `41`ns (102%)                  | `25,000,000`/sec      |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `129`ns (323%)        | `132`ns (330%)                 | `7,751,938`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `140`ns (350%)        | `203`ns (508%)                 | `7,142,857`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `172`ns (430%)        | `200`ns (500%)                 | `5,813,953`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `555`ns (1,388%)      | `649`ns (1,623%)               | `1,801,802`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `1,129`ns (2,823%)    | `1,171`ns (2,928%)             | `885,740`/sec         |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,745`ns (6,863%)    | `2,955`ns (7,388%)             | `364,299`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `212`ns (100%)        | `242`ns (114%)                 | `4,716,981`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `228`ns (108%)        | `256`ns (121%)                 | `4,385,965`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `330`ns (156%)        | `371`ns (175%)                 | `3,030,303`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `44`ns (100%)         | `69`ns (157%)                  | `22,727,273`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `230`ns (523%)        | `357`ns (811%)                 | `4,347,826`/sec       |

<!-- endblock(results) -->
