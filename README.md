META's MathLib - Very fast, high quality, platform-independent
====

Family of 37 high-precision math functions, guaranteeing same results across four backends: NEON, AVX2, AVX512 and SVE.

The functions comprise a full PyTorch math backend.
Header single.h can be added to a PyTorch build, alongside C flag AT_VEC_CUSTOM_MATH, to override math functions with these methods when using CPU as processing device.
An example of this usage can be found [here](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/cpu/vec/vec.h#L14)

Results are bitwise-equal across all architectures for non-NaN results.
For NaN outputs, in some cases the returned NaN may not be bitwise-equal across platforms, but all backends will produce a NaN in this case.

List of supported functions, with their Max ULP and some single-threaded benchmark numbers:

| Function | Max ULP | Nvidia Grace | AMD Turin | Apple M4 | AMD 9700X |
| ---  | ---   | ---   | --- | --- | --- |
| LN | 1.55 | 9.64 GB/s | 38.17 GB/s | 18.46 GB/s | 67.74 GB/s |
| LOG2 | 1.68 | 8.12 GB/s | 34.68 GB/s | 16.78 GB/s | 60.20 GB/s |
| LOG10 | 1.57 | 8.00 GB/s | 32.56 GB/s | 16.07 GB/s | 57.74 GB/s |
| EXP | 1.02 | 10.31 GB/s | 43.87 GB/s | 22.62 GB/s | 77.00 GB/s |
| POW | 0.50 * | 2.65 GB/s | 8.76 GB/s | 5.83 GB/s | 15.45 GB/s |
| SIN | 1.89 | 12.28 GB/s | 44.41 GB/s | 29.02 GB/s | 94.40 GB/s |
| COS | 1.97 | 9.22 GB/s | 36.01 GB/s | 23.68 GB/s | 75.09 GB/s |
| TAN | 1.96 | 7.17 GB/s | 26.89 GB/s | 15.67 GB/s | 52.94 GB/s |
| ACOS | 1.21 | 11.90 GB/s | 53.24 GB/s | 23.71 GB/s | 94.97 GB/s |
| ACOSH | 1.33 | 4.18 GB/s | 16.16 GB/s | 7.16 GB/s | 28.10 GB/s |
| ASIN | 1.59 | 12.29 GB/s | 50.29 GB/s | 25.38 GB/s | 89.55 GB/s |
| ASINH | 1.57 | 3.05 GB/s | 13.03 GB/s | 5.97 GB/s | 23.28 GB/s |
| ATAN | 1.59 | 12.87 GB/s | 44.21 GB/s | 25.84 GB/s | 79.93 GB/s |
| ATAN2 | 1.71 * | 10.42 GB/s | 45.05 GB/s | 22.92 GB/s | 78.50 GB/s |
| ATANH | 1.17 | 3.39 GB/s | 17.31 GB/s | 6.83 GB/s | 30.20 GB/s |
| CEIL | 0 (exact) | 63.42 GB/s | 90.26 GB/s | 127.66 GB/s | 122.28 GB/s |
| COPYSIGN | 0 (exact) | 67.81 GB/s | 91.51 GB/s | 121.31 GB/s | 165.41 GB/s |
| COSH | 1.76 | 6.66 GB/s | 30.14 GB/s | 16.94 GB/s | 54.24 GB/s |
| DIGAMMA | 1.44 | 1.20 GB/s | 3.99 GB/s | 2.03 GB/s | 7.30 GB/s |
| ERF | 1.48 | 7.84 GB/s | 29.29 GB/s | 16.10 GB/s | 52.35 GB/s |
| ERFC | 1.77 | 1.91 GB/s | 7.79 GB/s | 3.09 GB/s | 12.82 GB/s |
| ERFINV | 1.76 | 1.64 GB/s | 5.72 GB/s | 2.98 GB/s | 10.63 GB/s |
| EXP2 | 1.75 | 11.35 GB/s | 47.05 GB/s | 23.97 GB/s | 83.68 GB/s |
| EXPM1 | 1.29 | 9.63 GB/s | 41.01 GB/s | 22.45 GB/s | 73.96 GB/s |
| FLOOR | 0 (exact) | 62.60 GB/s | 90.34 GB/s | 124.99 GB/s | 155.72 GB/s |
| FMOD | 0 (exact) | 5.26 GB/s | 21.26 GB/s | 11.86 GB/s | 37.70 GB/s |
| HYPOT | 1.20 * | 19.77 GB/s | 66.96 GB/s | 39.80 GB/s | 117.38 GB/s |
| I0 | 0.72 | 2.28 GB/s | 8.10 GB/s | 5.41 GB/s | 15.29 GB/s |
| I0E | 0.77 | 3.13 GB/s | 9.62 GB/s | 6.56 GB/s | 17.28 GB/s |
| IGAMMA | 0.82 * | 0.17 GB/s | 0.25 GB/s | 0.27 GB/s | 0.51 GB/s |
| IGAMMAC | 1.14 * | 0.16 GB/s | 0.25 GB/s | 0.25 GB/s | 0.45 GB/s |
| LGAMMA | 0.92 | 0.79 GB/s | 2.63 GB/s | 1.38 GB/s | 4.77 GB/s |
| LOG1P | 1.34 | 9.75 GB/s | 44.51 GB/s | 20.45 GB/s | 78.43 GB/s |
| NEXTAFTER | 0 (exact) | 37.43 GB/s | 83.11 GB/s | 52.73 GB/s | 141.63 GB/s |
| ROUND | 0 (exact) | 61.75 GB/s | 89.97 GB/s | 123.83 GB/s | 161.31 GB/s |
| SINH | 1.55 | 3.12 GB/s | 13.62 GB/s | 4.94 GB/s | 24.49 GB/s |
| TANH | 1.50 | 2.84 GB/s | 8.15 GB/s | 4.86 GB/s | 14.84 GB/s |

Neoverse-V2 and M4 benchmarks used the NEON backend, while AMD Turin and AMD 9700X relied on AVX512.
Max ULPs marked with a '*' are worst case observed, over a search of over 2^42 inputs.
Both the benchmarking and Max ULP programs can be found in the tools folder.
Throughput was measured on processing 2^20 elements.

## License

META's MathLib is licensed under [BSD](LICENSE).
