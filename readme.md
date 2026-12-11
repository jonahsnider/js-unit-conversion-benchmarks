# JavaScript unit conversion benchmarks

Some benchmarks of community-made JavaScript/TypeScript libraries for converting units.

## Results

<!-- beginblock(results) -->

Generated automatically at Fri, 11 Dec 2026 10:14:46 GMT with Node.js v26.15.0 (V8 v14.6.202.34-node.58) on runnervm5g69j (Linux-x64 AMD EPYC 9V74 80-Core Processor)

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
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `120`ns (300%)        | `121`ns (303%)                 | `8,333,333`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `130`ns (325%)        | `140`ns (350%)                 | `7,692,308`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `180`ns (450%)        | `181`ns (453%)                 | `5,555,556`/sec       |
| [moment](https://npmjs.com/package/moment) (popular)               | `300`ns (750%)        | `310`ns (775%)                 | `3,333,333`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `441`ns (1,103%)      | `451`ns (1,128%)               | `2,267,574`/sec       |
| [dayjs](https://npmjs.com/package/dayjs) (popular)                 | `451`ns (1,128%)      | `481`ns (1,203%)               | `2,217,295`/sec       |
| [luxon](https://npmjs.com/package/luxon) (popular)                 | `881`ns (2,203%)      | `942`ns (2,355%)               | `1,135,074`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,452`ns (3,630%)    | `1,512`ns (3,780%)             | `688,705`/sec         |

### Convert 8192 bytes to the best applicable unit

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| [convert](https://npmjs.com/package/convert) (fast)                | `321`ns (100%)        | `340`ns (106%)                 | `3,115,265`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `931`ns (290%)        | `1,012`ns (315%)               | `1,074,114`/sec       |
| [byte-size](https://npmjs.com/package/byte-size) (popular)         | `15,415`ns (4,802%)   | `15,767`ns (4,912%)            | `64,872`/sec          |

### Convert 4 inches to millimeters

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `50`ns (100%)         | `60`ns (120%)                  | `20,000,000`/sec      |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `120`ns (240%)        | `141`ns (282%)                 | `8,333,333`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (240%)        | `130`ns (260%)                 | `8,333,333`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `120`ns (240%)        | `121`ns (242%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `190`ns (380%)        | `200`ns (400%)                 | `5,263,158`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `401`ns (802%)        | `421`ns (842%)                 | `2,493,766`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `1,603`ns (3,206%)    | `1,673`ns (3,346%)             | `623,830`/sec         |

### Convert 2.5 liters to cubic inches

| Library                                                            | Median execution time | 75th percentile execution time | Executions per second |
| ------------------------------------------------------------------ | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                                    | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast)                | `120`ns (300%)        | `130`ns (325%)                 | `8,333,333`/sec       |
| [convert-units](https://npmjs.com/package/convert-units) (popular) | `120`ns (300%)        | `130`ns (325%)                 | `8,333,333`/sec       |
| [simple-units](https://npmjs.com/package/simple-units) (fast)      | `120`ns (300%)        | `121`ns (303%)                 | `8,333,333`/sec       |
| [uom](https://npmjs.com/package/uom) (fast)                        | `391`ns (978%)        | `480`ns (1,200%)               | `2,557,545`/sec       |
| [safe-units](https://npmjs.com/package/safe-units) (fast)          | `962`ns (2,405%)      | `972`ns (2,430%)               | `1,039,501`/sec       |
| [js-quantities](https://npmjs.com/package/js-quantities) (popular) | `2,243`ns (5,608%)    | `2,293`ns (5,733%)             | `445,831`/sec         |

### Parse "10h" and convert it to milliseconds

| Library                                                   | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| [ms](https://npmjs.com/package/ms) (popular)              | `170`ns (100%)        | `180`ns (106%)                 | `5,882,353`/sec       |
| [@lukeed/ms](https://npmjs.com/package/@lukeed/ms) (fast) | `190`ns (112%)        | `200`ns (118%)                 | `5,263,158`/sec       |
| [convert](https://npmjs.com/package/convert) (fast)       | `251`ns (148%)        | `261`ns (154%)                 | `3,984,064`/sec       |

### Convert 24 hours to minutes, but with `bigint`s

| Library                                             | Median execution time | 75th percentile execution time | Executions per second |
| --------------------------------------------------- | --------------------- | ------------------------------ | --------------------- |
| math (baseline)                                     | `40`ns (100%)         | `40`ns (100%)                  | `25,000,000`/sec      |
| [convert](https://npmjs.com/package/convert) (fast) | `81`ns (203%)         | `140`ns (350%)                 | `12,345,679`/sec      |

<!-- endblock(results) -->
