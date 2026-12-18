# EZ — lossless compression benchmarks

> ### ⚠️ Registered algorithm · not available for commercial use · seeking partners
> **EZ is a proprietary lossless compression algorithm, registered with the Brazilian National Institute of Industrial Property (INPI) as a computer program under no. BR 51 2026 006967-0.**
> It is **not licensed and not available for commercial use**, and there is no product to download. This repository only publishes **measured results**.
> **We are looking for partners** (licensing, OEM / SDK integration, joint development or assignment of rights) in storage, backup, media archives, scientific and medical data.
>
> 🌐 **Website:** [acesso.saninfor.com](https://acesso.saninfor.com)  ·  ✉️ **Contact:** [contato@saninfor.com](mailto:contato@saninfor.com)

![EZ against six compressors: final size as percentage of the original](charts/overall.svg)

**689 real files, 79 formats, 33.2 GiB.** EZ ends at **62.0%** of the original size; the best of the five other compressors ends at 73.9%, a gain of **16%**. EZ produced the smallest output in **592 of 689 files**.

## Where the gains are

![EZ against the best competitor, by kind of data](charts/by-group.svg)

| Group | Files | Size | EZ | 7-Zip | Brotli | Zopfli | zstd | OpenZL |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| Text and structured data | 54 | 0.1 GiB | **11.7%** | 13.7% | 13.5% | 17.5% | 14.4% | 17.5% |
| Scientific data | 71 | 4.9 GiB | **24.1%** | 51.1% | 53.0% | 61.3% | 51.6% | 60.7% |
| Other binary data | 6 | 0.1 GiB | **25.6%** | 26.4% | 29.3% | 37.5% | 32.2% | 38.2% |
| Medical imaging | 161 | 4.0 GiB | **28.4%** | 38.1% | 39.5% | 41.4% | 39.6% | 42.0% |
| Geospatial and 3D | 142 | 2.8 GiB | **61.7%** | 78.0% | 78.9% | 82.0% | 79.8% | 82.1% |
| Documents | 17 | 0.1 GiB | **62.6%** | 94.8% | 94.4% | 95.8% | 94.8% | 96.3% |
| Images | 142 | 5.3 GiB | **73.5%** | 83.1% | 82.8% | 88.2% | 85.7% | 88.8% |
| AI models | 46 | 14.1 GiB | **78.2%** | 86.1% | 85.9% | 86.0% | 86.9% | 86.6% |
| Audio | 50 | 1.9 GiB | **83.3%** | 91.8% | 91.4% | 94.7% | 93.9% | 94.7% |
| **All files** | **689** | **33.2 GiB** | **62.0%** | 73.9% | 74.3% | 76.4% | 75.2% | 76.8% |

*Final size over original size, lower is better. Compression ratio only; "—" = not measured for that group.*

### Largest gains by file type

| File type | Kind of data | Files | EZ | Best competitor | Smaller than best by |
|---|---|--:|--:|--:|--:|
| `.h5ad` | Scientific data | 6 | **20.3%** | 66.9% (zstd) | 70% |
| `.gz` | Scientific data / Medical imaging | 18 | **36.9%** | 98.2% (Brotli) | 62% |
| `.nc` | Scientific data | 5 | **21.4%** | 47.7% (7-Zip) | 55% |
| `.h5` | Scientific data | 5 | **20.2%** | 37.0% (7-Zip) | 45% |
| `.shx` | Geospatial and 3D | 26 | **10.5%** | 18.9% (7-Zip) | 44% |
| `.aif` | Audio | 10 | **34.4%** | 54.2% (7-Zip) | 37% |
| `.pdf` | Documents | 17 | **62.6%** | 94.4% (Brotli) | 34% |
| `.dpx` | Images | 25 | **7.3%** | 10.9% (7-Zip) | 33% |
| `.shp` | Geospatial and 3D | 27 | **14.8%** | 21.0% (7-Zip) | 30% |
| `.tif` | Geospatial and 3D / Images | 106 | **58.6%** | 83.0% (Brotli) | 29% |
| `.png` | Images | 32 | **71.7%** | 100.0% (Zopfli) | 28% |
| `.tga` | Images | 60 | **33.1%** | 46.1% (7-Zip) | 28% |

Types with at least 5 files. All 83 types (1000 files) are in [`data/results-by-file-type.csv`](data/results-by-file-type.csv).

## Against specialist compressors

![EZ against ZipNN and Genozip on their own kind of data](charts/specialists.svg)

**AI model files vs ZipNN** — 46 files, 14.1 GiB, same files for every row

| Compressor | Setting | Final size |
|---|---|--:|
| **EZ** |  | **78.2%** |
| ZipNN | 0.5.4, best numeric type per file | 85.9% |
| 7-Zip | 7-Zip -mx9 | 86.1% |

**Genomic files vs Genozip** — 12 files, 0.4 GiB, same files for every row

| Compressor | Setting | Final size |
|---|---|--:|
| **EZ (equivalent)** | same content; the compressed file is not byte-identical | **32.5%** |
| **EZ (byte-exact)** | restores the identical file | **38.6%** |
| Genozip | 15.0.100, default, no reference file | 42.1% |
| 7-Zip | 7-Zip -mx9 | 95.4% |

These two compressors only cover part of the data, so they are compared only on files of their own niche, and the percentages are **not** comparable with the table above. In genomics, the "equivalent" row keeps the same content but does not return a byte-identical compressed file; the "byte-exact" row does.

## A public reference: the Silesia corpus

![Silesia corpus: five compressors](charts/silesia.svg)

[Silesia](https://sun.aei.polsl.pl/~sdeor/corpus/) is a public compression corpus created by Sebastian Deorowicz (Silesian University of Technology): 12 files of different kinds, 202 MB, which anyone can download and repeat. It is mostly text, databases, source code and executables, a kind of data where well-tuned general-purpose compressors are very strong, so this is a **tougher test** than the sets above. EZ finishes ahead overall (about 5% smaller than 7-Zip) and has the smallest file in 6 of 12 (`dickens`, `mr`, `ooffice`, `reymont`, `webster`, `x-ray`), although `ooffice` and `reymont` are ties within 0.1%. On six files (`mozilla`, `nci`, `osdb`, `samba`, `sao`, `xml`) 7-Zip or Brotli are ahead, by 0.1% to 22%.

| File | Content | Original | EZ | 7-Zip | Brotli | Zopfli | zstd | EZ vs best other |
|---|---|--:|--:|--:|--:|--:|--:|--:|
| `dickens` | English text (works of Dickens) | 9.7 MB | **22.4%** | 27.8% | 27.7% | 36.0% | 28.0% | -19.3% |
| `mozilla` | Executables and libraries (tar) | 48.8 MB | 26.7% | **26.1%** | 27.1% | 35.8% | 29.2% | +2.6% |
| `mr` | MRI scan (medical image) | 9.5 MB | **23.3%** | 27.6% | 28.3% | 34.6% | 30.9% | -15.3% |
| `nci` | Chemical structure database | 32.0 MB | 5.5% | 5.2% | **4.5%** | 8.2% | 4.8% | +22.1% |
| `ooffice` | Office suite library (DLL) | 5.9 MB | **39.4%** | 39.4% | 40.3% | 48.6% | 42.2% | ≈ tie |
| `osdb` | MySQL benchmark database | 9.6 MB | 28.6% | 28.3% | **27.9%** | 35.8% | 30.4% | +2.3% |
| `reymont` | Polish book (PDF) | 6.3 MB | **19.9%** | **19.9%** | 20.1% | 25.5% | 20.4% | ≈ tie |
| `samba` | Source code (tar) | 20.6 MB | 17.9% | **17.4%** | 17.4% | 23.6% | 18.0% | +2.7% |
| `sao` | Star catalogue (binary) | 6.9 MB | 60.9% | **60.9%** | 63.2% | 72.3% | 69.0% | +0.1% |
| `webster` | Reference book (HTML) | 39.5 MB | **16.7%** | 20.2% | 20.3% | 27.8% | 20.4% | -17.4% |
| `x-ray` | X-ray (medical image) | 8.1 MB | **44.6%** | 52.9% | 55.3% | 67.8% | 60.8% | -15.6% |
| `xml` | Collection of XML files | 5.1 MB | 8.5% | 8.5% | **8.1%** | 11.7% | 8.4% | +5.6% |

**Speed on the same files** (totals for the 12 files, one compressor at a time):

| Compressor | Final size | Compression | Compression speed | Decompression | Decompression speed |
|---|--:|--:|--:|--:|--:|
| **EZ (default mode)** | 21.81% | 1.1 min | 3.0 MB/s | 5.7 s | 35 MB/s |
| 7-Zip | 23.01% | 34.9 s | 5.8 MB/s | 1.6 s | 127 MB/s |
| Brotli | 23.39% | 5.3 min | 0.6 MB/s | 1.3 s | 150 MB/s |
| zstd | 24.77% | 1.2 min | 2.9 MB/s | 0.5 s | 422 MB/s |
| Zopfli | 30.53% | 10.4 min | 0.3 MB/s | 2.6 s | 77 MB/s |

*Final size over original size, lower is better; the smallest of each row is in bold. 7-Zip `-mx9` (multithreaded), Brotli `-q 11`, Zopfli `--i15`, zstd `--ultra -22` (one thread). EZ restoration verified byte for byte (SHA-256) on all 12 files, as were the other tools: 60 of 60 runs exact.*

## The trade-off: speed

EZ is built for **cold archive, long-term backup and distribution**: you compress once, and save space for the whole retention period. In compression EZ is faster than Brotli, Zopfli and zstd on this set, and slower than 7-Zip and OpenZL. Decompression is slower than every other compressor in the table.

Measured on December 17, 2026 on a separate 217-file corpus (2.0 GiB), each compressor running alone on the machine, one file at a time (AMD Ryzen 9 5900X (12 cores), 64 GB RAM, Windows 11). **Every file was restored and compared byte for byte.**

**About the EZ row.** EZ has a fast operating mode that writes the same file format; the times below were measured in it. The sizes in the rest of this page come from the default mode, which works longer. On the timed corpus the fast mode produced files less than 0.1% larger and compressed about 1.9 times faster than the default mode, so treat the table as the speed of the fast mode and the sizes as those of the default mode.

| Compressor | Compression time | Compression speed | Decompression time | Decompression speed |
|---|--:|--:|--:|--:|
| **EZ (fast mode)** | 5.6 min | 6.1 MB/s | 1.4 min | 25 MB/s |
| 7-Zip | 2.9 min | 11.6 MB/s | 0.4 min | 76 MB/s |
| Brotli | 1.0 h | 0.5 MB/s | 0.2 min | 160 MB/s |
| Zopfli | 59.3 min | 0.6 MB/s | 0.3 min | 113 MB/s |
| zstd | 6.2 min | 5.5 MB/s | 0.1 min | 418 MB/s |
| OpenZL | 0.7 min | 49.0 MB/s | 0.3 min | 116 MB/s |

## How it was measured

- **Real files**, not synthetic data; every compressor at its **maximum level**: 7-Zip `-mx9`, Brotli `-q 11`, Zopfli `--i15`, zstd `--ultra -22`, OpenZL 0.3.0 generic profile at level 22.
- **Ratio** (final size) comes from the 689-file general corpus. **Times** come only from the separate timed corpus, never from the ratio set.
- OpenZL was not measured on 1 file above 2 GB; Zopfli was not measured on 2 files (limit of 2 GB per file / one run with no output). Their percentages are computed over the files they did process.
- File names are not published. Results are aggregated by group and by file type.
- Full interactive reports, with every compressor side by side: **[acesso.saninfor.com/Desempenho](https://acesso.saninfor.com/Desempenho)** and **[/Tipos](https://acesso.saninfor.com/Tipos)**.

## Work with us

EZ is registered (BR 51 2026 006967-0) and **not available for commercial use**. If you store, move or archive large volumes of image, scientific, medical, audio, geospatial or AI-model data and want to cut storage and transfer costs, we would like to talk. We can run an evaluation on your own sample files, under NDA, with a per-file-type report.

- 🌐 https://acesso.saninfor.com
- ✉️ contato@saninfor.com

© SanInfor. All rights reserved. See [LICENSE](LICENSE).
