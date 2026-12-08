# ZChain experimental Alloy/RLP benchmark — 4 December 2026

The Zchain_X development build encoded **1,563,615 bytes** of Ethereum transaction RLP into **587,667 bytes**, compared with **595,374 bytes** for ZChain 8 on the same input. Each path restored the original bytes. These measurements characterize an experimental build and the documented test conditions.

## Corpus and codec-only timing

The input comprised 2,547 transactions from 12 blocks, serialized with Alloy. Its SHA-256 was `49bddfb310921a0d4aa0be22fd32356299588e871815bcb0d228633e77594ca6`. Tests ran on a 10-core Apple M4 with Apple Clang 21. Zchain_X used the O2 build and the native ZChain 8 reference used O3. Codec-only timing covered three series of 16 iterations per configuration with data already loaded.

| Build | Encoded bytes | Bytes saved vs raw | Encode | Decode |
| --- | ---: | ---: | ---: | ---: |
| ZChain 8 | 595,374 | 61.92% | 92.99 MiB/s | 64.06 MiB/s |
| Zchain_X development build | 587,667 | 62.42% | 110.58 MiB/s | 64.68 MiB/s |

The development build used 7,707 fewer bytes, a 1.29% reduction relative to the ZChain 8 output. The [published August Alloy benchmark](https://github.com/Zetako-Compression-Lab/ZChain-blockchain-native-lossless-compression-engine/blob/main/docs/ZCHAIN_8_ETHEREUM_SCHEMA_DIRECT_ALLOY_SUPPORTED_REPORT.md) used a separate 24-block corpus and reports its own throughput and byte counts.

## Parallel processing of independent frames

Each configuration ran three passes of 32 frames. Throughput divides total input bytes processed by elapsed time summed across the three passes. Each pass processes 50,035,680 input bytes. Measurement began after warm-up and excluded worker startup, file I/O and Alloy serialization. Encoded outputs matched the reference frame and decoded bytes matched the reference RLP.

| Zchain_X SDK configuration | Workers | Encode | Decode |
| --- | ---: | ---: | ---: |
| Threads | 1 | 113.67 MiB/s | 67.54 MiB/s |
| Threads | 2 | 122.80 MiB/s | 69.60 MiB/s |
| Threads | 4 | 123.76 MiB/s | 68.18 MiB/s |
| Threads | 8 | 121.31 MiB/s | 70.62 MiB/s |
| Processes | 1 | 109.79 MiB/s | 68.37 MiB/s |
| Processes | 2 | 209.22 MiB/s | 112.26 MiB/s |
| Processes | 4 | 367.96 MiB/s | 183.03 MiB/s |
| Processes | 8 | 462.48 MiB/s | 247.62 MiB/s |

Process-level parallelism increased aggregate throughput for independent inputs. The test did not measure parallel decoding of a single frame. A separate threaded prototype was also evaluated and remains experimental.
