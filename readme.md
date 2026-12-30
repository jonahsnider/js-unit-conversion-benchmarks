# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Wed, 30 Dec 2026 10:19:43 GMT with Node.js v26.15.1 (V8 v14.6.202.34-node.59) on runnervmee2he (Linux-x64 INTEL(R) XEON(R) PLATINUM 8573C)

Each test was called 10,000 times to allow the runtime to warmup.
Afterward 100,000 trials were performed for each library.
Information about the execution times are shown below.
Lower execution times and higher executions per second are better.

A baseline of raw math is included when relevant.

If you want a different library to be added to the benchmark, make an issue or create a pull request if you're comfortable.

### Convert 24 hours to minutes

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `48`ns (100%)         | `51`ns (106%)                  | `20,833,333`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `119`ns (248%)        | `124`ns (258%)                 | `8,403,361`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `131`ns (273%)        | `145`ns (302%)                 | `7,633,588`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `145`ns (302%)        | `149`ns (310%)                 | `6,896,552`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `205`ns (427%)        | `230`ns (479%)                 | `4,878,049`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `339`ns (706%)        | `350`ns (729%)                 | `2,949,853`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `455`ns (948%)        | `486`ns (1,013%)               | `2,197,802`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `473`ns (985%)        | `489`ns (1,019%)               | `2,114,165`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `976`ns (2,033%)      | `1,040`ns (2,167%)             | `1,024,590`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,591`ns (3,315%)    | `1,642`ns (3,421%)             | `628,536`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `335`ns (100%)        | `357`ns (107%)                 | `2,985,075`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `986`ns (294%)        | `1,087`ns (324%)               | `1,014,199`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `18,271`ns (5,454%)   | `18,767`ns (5,602%)            | `54,732`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `74`ns (100%)         | `77`ns (104%)                  | `13,513,514`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `124`ns (168%)        | `131`ns (177%)                 | `8,064,516`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `128`ns (173%)        | `136`ns (184%)                 | `7,812,500`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `139`ns (188%)        | `146`ns (197%)                 | `7,194,245`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `197`ns (266%)        | `226`ns (305%)                 | `5,076,142`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `478`ns (646%)        | `496`ns (670%)                 | `2,092,050`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,689`ns (2,282%)    | `1,756`ns (2,373%)             | `592,066`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `44`ns (100%)         | `46`ns (105%)                  | `22,727,273`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `134`ns (305%)        | `143`ns (325%)                 | `7,462,687`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `146`ns (332%)        | `152`ns (345%)                 | `6,849,315`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `147`ns (334%)        | `155`ns (352%)                 | `6,802,721`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `494`ns (1,123%)      | `560`ns (1,273%)               | `2,024,291`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `1,186`ns (2,695%)    | `1,211`ns (2,752%)             | `843,170`/sec         |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,357`ns (5,357%)    | `2,427`ns (5,516%)             | `424,268`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `162`ns (100%)        | `170`ns (105%)                 | `6,172,840`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `193`ns (119%)        | `198`ns (122%)                 | `5,181,347`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `239`ns (148%)        | `256`ns (158%)                 | `4,184,100`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `49`ns (100%)         | `51`ns (104%)                  | `20,408,163`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `113`ns (231%)        | `178`ns (363%)                 | `8,849,558`/sec       |

<!-- endblock(results) -->
