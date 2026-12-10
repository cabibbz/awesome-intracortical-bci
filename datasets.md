# Human intracortical datasets at a glance

Size, participants and format of every human intracortical dataset in the [main list](README.md#human-intracortical), with the things worth knowing before you download. Facts come from the Dryad and DANDI records and each release's README, checked in November 2026 while building [ibci-datasets](https://github.com/cabibbz/ibci-datasets); the releases it reads were also checked file by file. "n/s" means the release's documentation does not state it.

Most of these releases hold threshold crossings and spike-band power in fixed bins, not raw voltage. Several also ship Python pickles or Keras, PyTorch or TensorFlow model files: loading those can run code, and the neural data never need them.

| Dataset | Participants | Size (GB) | Bin (ms) | Threshold | Layout | License | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Willett 2021 handwriting](https://datadryad.org/dataset/doi:10.5061/dryad.wh70rxwmv) | T5 | 1.41 | 10 | n/s | trials | CC0 | The data dictionary is a PDF; the companion notebooks show the layout. |
| [Willett 2023 speech](https://datadryad.org/dataset/doi:10.5061/dryad.x69p8czpq) | T12 | 80.44 | 20 | n/s | trials | CC0 | About 60 GB of the release is language models and derived files. Thresholds for tx2 to tx4 are documented only in sub-readmes. |
| [Card 2024 speech](https://datadryad.org/dataset/doi:10.5061/dryad.dncjsxm85) | T15 | 11.59 | 20 | -4.5 RMS | trials | CC0 | 45 sessions over 20 months, per-trial HDF5. Features are z-scored over the preceding 20 trials. The test split has no labels (Brain-to-Text '25). Skip the .pkl files and the pretrained model. |
| [Wairagkar 2025 voice synthesis](https://datadryad.org/dataset/doi:10.5061/dryad.2280gb64f) | T15 | 26.87 | 10 | n/s | trials | CC0 | Features are log-transformed, normalized and smoothed. Ships Keras models; the data do not need them. |
| [Kunz 2025 inner speech](https://datadryad.org/dataset/doi:10.5061/dryad.gf1vhhn1j) | T12, T15, T16, T17 | 10.80 | 10-20 | n/s | continuous | CC0 | Eleven task folders, with readmes inside the zips. One T15 file repeats four Card 2024 blocks trial for trial, and three T12 files store negative counts as uint8 ([errata](https://github.com/cabibbz/ibci-datasets/blob/main/ERRATA.md)). |
| [Srinivasan 2026 speech modes](https://datadryad.org/dataset/doi:10.5061/dryad.2547d7x5w) | T15, T16 | 2.47 | 10 | -4.5 RMS | trials | CC0 | Per-trial .mat files. The 2023 T15 word-loudness files use a different electrode order from Card 2024 ([errata](https://github.com/cabibbz/ibci-datasets/blob/main/ERRATA.md)). |
| [Jude 2026 anarthria speech](https://datadryad.org/dataset/doi:10.5061/dryad.vq83bk481) | T17 | 18.98 | 10 | -3.5 SD | continuous | CC0 | Continuous per-block streams with NSP and Redis clocks. T17 has six arrays, but the files hold 512 features. |
| [Jude 2026 bimanual typing](https://datadryad.org/dataset/doi:10.5061/dryad.cz8w9gjjk) | T17, T18 | 38.02 | 10 | -3.5 SD | continuous | CC0 | Same block layout as the anarthria release; 18.6 GB of it is language models. |
| [Singer-Clark 2025 speech-cortex cursor](https://datadryad.org/dataset/doi:10.5061/dryad.prr4xgxzq) | T15 | 1.47 | 10 | n/s | continuous | CC0 | One .mat per block with cursor and click behaviour. Threshold level not stated; `t15_day00202_words.mat` is undocumented. |
| [Fan 2023 plug-and-play stability](https://datadryad.org/dataset/doi:10.5061/dryad.hqbzkh1p6) | T5 | 3.57 | 20 | -4.5 RMS | trials | CC0 | FALCON H2 repackages these sessions plus five withheld ones. |
| [Wilson 2025 unsupervised recalibration](https://datadryad.org/dataset/doi:10.5061/dryad.1jwstqk6g) | T5 | 1.69 | n/s | n/s | continuous | CC0 | Unnamed positional struct fields. The companion code says one day has its arrays swapped. |
| [Pun 2024 recording instability](https://datadryad.org/dataset/doi:10.5061/dryad.n2z34tn5s) | T5, T11 | 0.41 | 20 | -3.5 RMS | continuous | CC0 | `nctx` is a rate in Hz (count x 50) with outlier bins interpolated. Two 96-channel arrays. |
| [Hahn 2026 array performance](https://datadryad.org/dataset/doi:10.5061/dryad.x0k6djj1h) | T2, T3, T5, T6, T7, T8, T9, T10, T11 | 84.73 | 10 | six thresholds | continuous | CC0 | The decoding subset covers 9 participants; the array-yield subset (14 participants) is not time-aligned across arrays. |
| [Deo 2026 whole-body mosaic](https://datadryad.org/dataset/doi:10.5061/dryad.mpg4f4rg5) | T5, T11, T12, T15, T16, T17 | 0.38 | 20 | n/s | continuous | CC0 | Multi-unit channels and sorted units share one matrix (split them with `chanSets`). Array names are lab codes, and the T15 columns are probably not in Card 2024's order ([errata](https://github.com/cabibbz/ibci-datasets/blob/main/ERRATA.md)). Participants C1 and C2 are hosted separately on DABI. |
| [Rigotti-Thompson 2026 preparatory activity](https://datadryad.org/dataset/doi:10.5061/dryad.brv15dvr9) | T5, T11, T16 | 1.54 | 10-20 | n/s | trials | CC0 | Figure-specific, heavily smoothed files. The fig5 continuous blocks keep all channels and are the most useful for modelling. |
| [Gusman 2025 drag-and-drop](https://datadryad.org/dataset/doi:10.5061/dryad.98sf7m0v1) | T5, T11 | 8.23 | 20 | n/s | continuous | CC0 | 1,344 features per bin, including five LFP bands. MATLAB categorical fields. |
| [Gusman 2026 observation and anthropomorphicity](https://datadryad.org/dataset/doi:10.5061/dryad.37pvmcw08) | T11, T17 | 0.23 | 20 | n/s | sorted units | CC0 | Sorted single units. |
| [Deo 2024 bimanual cursor control](https://datadryad.org/dataset/doi:10.5061/dryad.sn02v6xbb) | T5 | 0.14 | 20 | n/s | trials | CC0 | |
| [Willsey 2025 finger decoding and quadcopter](https://datadryad.org/dataset/doi:10.5061/dryad.1jwstqk4f) | T5 | 0.18 | n/s | n/s | continuous | CC0 | Ships PyTorch .pt decoders; the data do not need them. |
| [Vargas-Irwin 2025 gestures](https://datadryad.org/dataset/doi:10.5061/dryad.cvdncjtcq) | T5, T11 | 1.72 | 20 | n/s | trials | CC0 | Only significantly modulated features are kept, so channel identity is unclear. |
| [FALCON H1](https://dandiarchive.org/dandiset/000954) | one Pitt participant | 0.10 | 20 | n/s | continuous | CC-BY 4.0 | NWB. Evaluation sessions are held out for the FALCON benchmark. |
| [FALCON H2](https://dandiarchive.org/dandiset/000950) | T5 | 1.22 | 20 | n/s | trials | CC-BY 4.0 | NWB, built from the Fan 2023 sessions. |
| [Caltech PPC finger movements](https://dandiarchive.org/dandiset/000147) | P1 | 0.08 | n/s | n/s | sorted units | CC-BY 4.0 | NWB, sorted units. |
| [Caltech finger movements, left and right](https://dandiarchive.org/dandiset/000252) | P1, N1 | 0.04 | n/s | n/s | sorted units | CC-BY 4.0 | NWB, sorted units. |

Layout: "trials" means the release is cut into trials; "continuous" means whole blocks with event times; "sorted units" means spike times or rates of sorted neurons.

Corrections are welcome as an issue or pull request.
