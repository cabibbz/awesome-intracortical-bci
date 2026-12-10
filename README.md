# Awesome Intracortical BCI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of public datasets, benchmarks, decoders, real-time systems and tools for implanted brain-computer interfaces: intracortical arrays first, with ECoG, sEEG and endovascular work where it overlaps.

EEG already has good lists (see [Related lists](#related-lists)). This one covers what sits under the skull: Utah arrays, microwires, Neuropixels in humans, and the code behind the clinical speech, handwriting and cursor BCIs. Everything listed is publicly downloadable, though many paper repos carry no license, so check before reusing code. Descriptions were checked against their sources in December 2026; links are checked weekly.

## Contents

- [Where to start](#where-to-start)
- [Datasets](#datasets)
  - [Human intracortical](#human-intracortical)
  - [Non-human primate motor](#non-human-primate-motor)
  - [Human ECoG and sEEG](#human-ecog-and-seeg)
  - [Raw broadband](#raw-broadband)
- [Benchmarks and competitions](#benchmarks-and-competitions)
- [Decoders from clinical papers](#decoders-from-clinical-papers)
  - [Speech and voice](#speech-and-voice)
  - [Handwriting and typing](#handwriting-and-typing)
  - [Cursor and reach](#cursor-and-reach)
- [Decoder stability and recalibration](#decoder-stability-and-recalibration)
- [Population and foundation models](#population-and-foundation-models)
- [Real-time systems](#real-time-systems)
- [Acquisition and device SDKs](#acquisition-and-device-sdks)
- [Spike sorting and data standards](#spike-sorting-and-data-standards)
- [Public code from companies](#public-code-from-companies)
- [Reviews](#reviews)
- [Related lists](#related-lists)

## Where to start

- [FALCON data demos](https://github.com/snel-repo/falcon-challenge/tree/main/data_demos) - Notebooks that load and plot each FALCON dataset (human reach, human handwriting, monkey and songbird); small NWB files.
- [Neural Latents Benchmark tutorial](https://github.com/neurallatents/nlb_tools/blob/main/examples/tutorials/basic_example.ipynb) - Load a monkey motor-cortex dataset, prepare it for a model and score the result with `nlb_tools`.
- [Speech decoder walkthrough](https://github.com/fwillett/speechBCI/tree/main/AnalysisExamples) - Notebooks that build training data, train the Willett 2023 RNN phoneme decoder and run inference, step by step.
- [Brain-to-Text '25 baseline](https://github.com/Neuroprosthetics-Lab/nejm-brain-to-text/tree/main/model_training) - Training and evaluation scripts for the Card 2024 RNN decoder.
- [POYO example](https://github.com/neuro-galaxy/torch_brain/tree/main/examples/poyo) - Minimal POYO training run with torch_brain on public monkey reaching data.

## Datasets

### Human intracortical

Nearly all of these come from the BrainGate consortium, are released CC0 on Dryad, and ship processed features (threshold crossings and spike-band power in 10 or 20 ms bins), not raw voltage. Sizes, bin widths, layouts and known problems for each are in [Human datasets at a glance](datasets.md).

To load several of them in one format (NWB or torch_brain), and for known differences between releases (some T15 files use a different electrode order from Card 2024, and Kunz 2025 repeats some Card 2024 recordings), see [ibci-datasets](https://github.com/cabibbz/ibci-datasets) and its [errata](https://github.com/cabibbz/ibci-datasets/blob/main/ERRATA.md).

- [Willett 2021 handwriting](https://datadryad.org/dataset/doi:10.5061/dryad.wh70rxwmv) - Attempted handwriting from participant T5; 1,000 sentences, 2×96 electrodes. Paper: [Nature 2021](https://doi.org/10.1038/s41586-021-03506-2). Code: [fwillett/handwritingBCI](https://github.com/fwillett/handwritingBCI).
- [Willett 2023 speech](https://datadryad.org/dataset/doi:10.5061/dryad.x69p8czpq) - Attempted speech from T12 (ALS); 12,100 sentences. Data behind Brain-to-Text '24. Paper: [Nature 2023](https://doi.org/10.1038/s41586-023-06377-x). Code: [fwillett/speechBCI](https://github.com/fwillett/speechBCI).
- [Card 2024 speech](https://datadryad.org/dataset/doi:10.5061/dryad.dncjsxm85) - T15 (ALS), 10,948 sentences over 45 sessions and 20 months, 512 features per 20 ms bin. Data behind Brain-to-Text '25. Paper: [NEJM 2024](https://doi.org/10.1056/NEJMoa2314132). Code: [Neuroprosthetics-Lab/nejm-brain-to-text](https://github.com/Neuroprosthetics-Lab/nejm-brain-to-text).
- [Wairagkar 2025 voice synthesis](https://datadryad.org/dataset/doi:10.5061/dryad.2280gb64f) - Instantaneous brain-to-voice from 256 electrodes. Paper: [Nature 2025](https://doi.org/10.1038/s41586-025-09127-3). Code: [Neuroprosthetics-Lab/brain-to-voice-2025](https://github.com/Neuroprosthetics-Lab/brain-to-voice-2025).
- [Kunz 2025 inner speech](https://datadryad.org/dataset/doi:10.5061/dryad.gf1vhhn1j) - Attempted versus imagined speech in four participants. Paper: [Cell 2025](https://doi.org/10.1016/j.cell.2025.06.015). Code: [nptl-stanford/inner_speech](https://github.com/nptl-stanford/inner_speech).
- [Srinivasan 2026 speech modes](https://datadryad.org/dataset/doi:10.5061/dryad.2547d7x5w) - Speech modes and loudness. Paper: [Nature Communications 2026](https://doi.org/10.1038/s41467-026-71284-4). Code: [Neuroprosthetics-Lab/srinivasan-speech-modes](https://github.com/Neuroprosthetics-Lab/srinivasan-speech-modes).
- [Jude 2026 anarthria speech](https://datadryad.org/dataset/doi:10.5061/dryad.vq83bk481) - Speech decoding after long-term loss of speech. Paper: [Cell Reports 2026](https://doi.org/10.1016/j.celrep.2026.117162). Code: [justin-jude/anarthria-speech-bci](https://github.com/justin-jude/anarthria-speech-bci).
- [Jude 2026 bimanual typing](https://datadryad.org/dataset/doi:10.5061/dryad.cz8w9gjjk) - Two-handed attempted typing. Paper: [Nature Neuroscience 2026](https://doi.org/10.1038/s41593-026-02218-y). Code: [justin-jude/typingBCI](https://github.com/justin-jude/typingBCI).
- [Singer-Clark 2025 speech-cortex cursor](https://datadryad.org/dataset/doi:10.5061/dryad.prr4xgxzq) - 2-D cursor control from ventral precentral gyrus arrays. Paper: [J. Neural Eng. 2025](https://doi.org/10.1088/1741-2552/add0e5). Code: [Neuroprosthetics-Lab/BCI-cursor-control-from-speech-motor-cortex](https://github.com/Neuroprosthetics-Lab/BCI-cursor-control-from-speech-motor-cortex).
- [Fan 2023 plug-and-play stability](https://datadryad.org/dataset/doi:10.5061/dryad.hqbzkh1p6) - 21 handwriting-BCI sessions over about a year (T5), for testing decoder stability; FALCON H2 repackages them with five withheld sessions. Paper: [NeurIPS 2023](https://doi.org/10.52202/075280-1831). Code: [cffan/CORP](https://github.com/cffan/CORP).
- [Wilson 2025 unsupervised recalibration](https://datadryad.org/dataset/doi:10.5061/dryad.1jwstqk6g) - Long-term cursor-control sessions. Paper: [Nature Biomedical Engineering 2025](https://doi.org/10.1038/s41551-025-01536-z). Code: [guyhwilson/nonstationarities](https://github.com/guyhwilson/nonstationarities).
- [Pun 2024 recording instability](https://datadryad.org/dataset/doi:10.5061/dryad.n2z34tn5s) - Chronic signal instability in Utah arrays (T5, T11). Paper: [Communications Biology 2024](https://doi.org/10.1038/s42003-024-06784-4). Code: [ewinapun/MINDFUL](https://github.com/ewinapun/MINDFUL).
- [Hahn 2026 array performance](https://datadryad.org/dataset/doi:10.5061/dryad.x0k6djj1h) - Microelectrode-array longevity across participants. Paper: [Nature Medicine 2026](https://doi.org/10.1038/s41591-026-04530-3). Code: [nptl-stanford/array-paper](https://github.com/nptl-stanford/array-paper).
- [Deo 2026 whole-body mosaic](https://datadryad.org/dataset/doi:10.5061/dryad.mpg4f4rg5) - Whole-body movement map in precentral gyrus. Paper: [Nature 2026](https://doi.org/10.1038/s41586-026-10653-x). Code: [d-r-deo/pcg-mosaic](https://github.com/d-r-deo/pcg-mosaic).
- [Rigotti-Thompson 2026 preparatory activity](https://datadryad.org/dataset/doi:10.5061/dryad.brv15dvr9) - Movement preparation in human motor cortex. Paper: [Current Biology 2026](https://doi.org/10.1016/j.cub.2026.07.040). Code: [snel-repo/human-preparatory-activity-paper](https://github.com/snel-repo/human-preparatory-activity-paper).
- [Gusman 2025 drag-and-drop](https://datadryad.org/dataset/doi:10.5061/dryad.98sf7m0v1) - Drag-and-drop cursor control; features include five LFP bands. Paper: [J. Neural Eng. 2025](https://doi.org/10.1088/1741-2552/adb180). Code: [jgusman/drag-and-drop](https://github.com/jgusman/drag-and-drop).
- [Gusman 2026 observation and anthropomorphicity](https://datadryad.org/dataset/doi:10.5061/dryad.37pvmcw08) - Sorted single units while observing actions. Paper: [PNAS 2026](https://doi.org/10.1073/pnas.2537457123). Code: [jgusman/anthropomorphicity](https://github.com/jgusman/anthropomorphicity).
- [Deo 2024 bimanual cursor control](https://datadryad.org/dataset/doi:10.5061/dryad.sn02v6xbb) - One- and two-handed movement and two-cursor control (T5). Paper: [Scientific Reports 2024](https://doi.org/10.1038/s41598-024-51617-3). Code: [d-r-deo/bimanualBCI](https://github.com/d-r-deo/bimanualBCI).
- [Willsey 2025 finger decoding and quadcopter](https://datadryad.org/dataset/doi:10.5061/dryad.1jwstqk4f) - Five-finger decoding and virtual quadcopter control (T5). Paper: [Nature Medicine 2025](https://doi.org/10.1038/s41591-024-03341-8). Code: [WillseyBCILab/BCI_Finger_Decoding_Quadcopter](https://github.com/WillseyBCILab/BCI_Finger_Decoding_Quadcopter).
- [Vargas-Irwin 2025 gestures](https://datadryad.org/dataset/doi:10.5061/dryad.cvdncjtcq) - Gesture encoding in motor cortex ensembles. Paper: [Communications Biology 2025](https://doi.org/10.1038/s42003-025-08557-z). Code: [cvargasi/GestureEncoding](https://github.com/cvargasi/GestureEncoding).
- [FALCON H1](https://dandiarchive.org/dandiset/000954) - 7-DoF attempted reach (Pitt), NWB on DANDI (draft dandiset, not yet published). Paper: [NeurIPS 2024](https://doi.org/10.52202/079017-2439).
- [FALCON H2](https://dandiarchive.org/dandiset/000950) - Attempted handwriting (Stanford), NWB on DANDI. Paper: [NeurIPS 2024](https://doi.org/10.52202/079017-2439).
- [Caltech PPC finger movements](https://dandiarchive.org/dandiset/000147) - Posterior parietal sorted units during attempted finger movements (Andersen lab), NWB. Paper: [eLife 2022](https://doi.org/10.7554/eLife.74478).
- [Caltech finger movements, left and right](https://dandiarchive.org/dandiset/000252) - Posterior parietal and motor-cortex units from two participants (Andersen lab), NWB. Paper: [J. Neural Eng. 2023](https://doi.org/10.1088/1741-2552/acd3b1).

### Non-human primate motor

- [O'Doherty 2017 reaching](https://zenodo.org/records/788569) - Self-paced reaches to targets on a grid by two macaques, with sorted spikes from M1 (plus S1 in some sessions).
- [Churchland 2012 reaching](https://dandiarchive.org/dandiset/000070) - Delayed center-out and maze reaching. Paper: [Nature 2012](https://doi.org/10.1038/nature11129).
- [Even-Chen 2019 premotor delay activity](https://dandiarchive.org/dandiset/000121) - Utah arrays in motor and premotor cortex of two macaques across four cursor-movement task designs, with threshold crossings, LFP, and hand, eye and cursor position, NWB. Paper: [PLOS Computational Biology 2019](https://doi.org/10.1371/journal.pcbi.1006808).
- [Neural Latents Benchmark datasets](https://neurallatents.github.io/datasets) - MC_Maze, MC_RTT, Area2_Bump and DMFC_RSG on DANDI, with test data now public.
- [NeuroTask](https://github.com/catniplab/NeuroTask) - Six macaque motor-cortex datasets (148 sessions, 19 animals, 7 tasks) put in one schema for multi-task and multi-session modelling, with baseline notebooks; NWB on DANDI and Parquet on Kaggle.
- [FALCON M1, M2 and B1](https://github.com/snel-repo/falcon-challenge) - Monkey reach, finger and songbird datasets in the FALCON benchmark.
- [Temmar 2025 LINK](https://dandiarchive.org/dandiset/001201) - Long-term finger-movement recordings across years. Paper: [NeurIPS 2025](https://doi.org/10.52202/085713-4642).
- [Saussus 2026 VR navigation](https://datadryad.org/dataset/doi:10.5061/dryad.2bvq83c34) - Macaque BCI navigation in virtual reality. Paper: [Science Advances 2026](https://doi.org/10.1126/sciadv.adw3876).
- [Perich 2018 long-term reaching](https://dandiarchive.org/dandiset/000688) - M1 and PMd recordings from macaques during center-out and random-target reaching across many sessions, NWB. Paper: [Neuron 2018](https://doi.org/10.1016/j.neuron.2018.09.030).
- [Karpowicz 2025 NoMAD data](https://datadryad.org/dataset/doi:10.5061/dryad.q83bk3jtp) - Monkey motor-cortex recordings across days used to evaluate NoMAD. Paper: [Nature Communications 2025](https://doi.org/10.1038/s41467-025-59652-y). Code: [snel-repo/nomad](https://github.com/snel-repo/nomad).
- [Ma 2023 adversarial alignment data](https://datadryad.org/dataset/doi:10.5061/dryad.cvdncjt7n) - Monkey motor-cortex recordings across days, used to test adversarial alignment of a fixed decoder. Paper: [eLife 2023](https://doi.org/10.7554/eLife.84296). Code: [limblab/adversarial_BCI](https://github.com/limblab/adversarial_BCI).
- [Mender 2023 finger context](https://datadryad.org/dataset/doi:10.5061/dryad.p2ngf1vtn) - Two macaques controlling virtual fingers with a BMI across changes in task context (Chestek lab). Paper: [eLife 2023](https://doi.org/10.7554/eLife.82598).
- [Athalye and Khanna 2023 cursor BMI](https://dandiarchive.org/dandiset/000404) - Binned spikes from chronic microwire arrays in PMd and M1 of macaques during 2-D cursor BMI control, NWB. Paper: [Current Biology 2023](https://doi.org/10.1016/j.cub.2023.06.027). Code: [pkhanna104/bmi_dynamics_code](https://github.com/pkhanna104/bmi_dynamics_code).
- [De Schrijver 2026 ventral premotor BMI](https://datadryad.org/dataset/doi:10.5061/dryad.jsxksn0qd) - Utah arrays in F5c, PMd and M1 of two macaques during online cursor and avatar control. Paper: [Scientific Reports 2026](https://doi.org/10.1038/s41598-026-38536-1).
- [Trautmann 2021 optical BCI](https://datadryad.org/dataset/doi:10.5061/dryad.cnp5hqc4k) - Two-photon calcium imaging of dendrites in macaque PMd and M1, the signals that drove an online optical BCI: raw imaging from one session (5.4 GB) and per-ROI tuning statistics from all 36 imaging sessions. Imaging, not electrode data. Paper: [Nature Communications 2021](https://doi.org/10.1038/s41467-021-23884-5). Code: [Zenodo](https://doi.org/10.5281/zenodo.4766453).

### Human ECoG and sEEG

- [AJILE12](https://dandiarchive.org/dandiset/000055) - Naturalistic ECoG plus pose from 12 people, about 850 GB. Paper: [Scientific Data 2022](https://doi.org/10.1038/s41597-022-01280-y).
- [Miller ECoG library](https://purl.stanford.edu/zk881ps0522) - 204 datasets from 34 patients across classic tasks.
- [Bouchard and Chang consonant-vowel ECoG](https://dandiarchive.org/dandiset/000019) - Speech-production ECoG. Paper: [Nature 2013](https://doi.org/10.1038/nature11911).
- [Podcast ECoG](https://openneuro.org/datasets/ds005574) - ECoG while listening to a podcast.
- [Brain Treebank](https://arxiv.org/abs/2411.08343) - About 40 hours of sEEG during movies with parsed words; base of the Neuroprobe benchmark.
- [Dutch sEEG single-word production](https://github.com/neuralinterfacinglab/SingleWordProductionDutch) - Verwoert et al. 2022 speech sEEG with code.
- [VocalMind](https://zenodo.org/records/14696348) - Mandarin speech sEEG from CUHK-Shenzhen.
- [BCI2000 and CorTec Brain Interchange](https://dandiarchive.org/dandiset/000571) - Recordings from a fully implanted closed-loop system.
- [Natraj 2025 ECoG BCI](https://dandiarchive.org/dandiset/001535) - Long-term 128-channel ECoG over sensorimotor cortex while a participant with tetraplegia controls a 3-D directional BCI, NWB. Paper: [Cell 2025](https://doi.org/10.1016/j.cell.2025.02.001).
- [Vansteensel 2016 fully implanted ECoG BCI](https://datadryad.org/dataset/doi:10.5061/dryad.k9f10) - Two example runs (a click task and a target task, about 0.35 MB) from a fully implanted ECoG BCI in a person with late-stage ALS. Paper: [NEJM 2016](https://doi.org/10.1056/nejmoa1608085).
- [BCI Competition IV dataset 4](https://bbci.de/competition/iv/) - ECoG with data-glove finger flexion from three epilepsy patients, with the competition's fixed train and test split (2008).
- [Pahwa 2015 wake and sleep ECoG](https://datadryad.org/dataset/doi:10.5061/dryad.4f92n) - Subdural ECoG from four people during wakefulness and sleep, used to switch a BCI on or off from the user's state, about 4.4 GB. Paper: [PLOS ONE 2015](https://doi.org/10.1371/journal.pone.0142947).

### Raw broadband

- [Neuralink Compression Challenge](https://github.com/phoboslab/neuralink_brainwire) - One hour of 1,024-channel, 20 kHz, 10-bit monkey recordings; the only public raw data from a commercial implant. Neuralink's original challenge page is offline as of November 2026, so this links the most-starred community entry, which documents the data. No license stated.
- [Paulk 2022 human Neuropixels](https://datadryad.org/dataset/doi:10.5061/dryad.d2547d840) - Acute intraoperative Neuropixels recordings from human cortex; about 137 GB. Paper: [Nature Neuroscience 2022](https://doi.org/10.1038/s41593-021-00997-0).
- [Chung 2022 human Neuropixels](https://datadryad.org/dataset/doi:10.7272/Q6ST7N3B) - Raw broadband and LFP from intraoperative Neuropixels recordings in human cortex (UCSF); about 283 GB. Paper: [Neuron 2022](https://doi.org/10.1016/j.neuron.2022.05.007).

## Benchmarks and competitions

- [Brain-to-Text '24](https://eval.ai/web/challenges/challenge-page/2099/overview) - Word error rate on Willett 2023; submissions close on 13 January 2027.
- [Brain-to-Text '25](https://www.kaggle.com/competitions/brain-to-text-25) - Kaggle competition on Card 2024 data; 466 teams.
- [FALCON](https://github.com/snel-repo/falcon-challenge) - Few-shot decoding on held-out sessions across five datasets, with Docker submissions to EvalAI.
- [Neural Latents Benchmark](https://github.com/neurallatents/nlb_tools) - Latent-dynamics modeling; evaluation closed January 2026, test data released.
- [Neuroprobe](https://github.com/insight-neuro/neuroprobe) - Decoding tasks across vision, language and audio on the Brain Treebank sEEG, for evaluating intracranial foundation models.

## Decoders from clinical papers

Most of these are offline reproductions of published results, not the deployed real-time systems.

### Speech and voice

- [fwillett/speechBCI](https://github.com/fwillett/speechBCI) - GRU phoneme decoder plus n-gram language model from Willett 2023.
- [cffan/neural_seq_decoder](https://github.com/cffan/neural_seq_decoder) - Compact PyTorch phoneme decoder for Willett 2023 data.
- [Neuroprosthetics-Lab/nejm-brain-to-text](https://github.com/Neuroprosthetics-Lab/nejm-brain-to-text) - RNN decoder with 5-gram and OPT rescoring from Card 2024; the Brain-to-Text '25 baseline.
- [Neuroprosthetics-Lab/phoneme-to-words-lm](https://github.com/Neuroprosthetics-Lab/phoneme-to-words-lm) - Phoneme-to-word decoding with KenLM n-gram models and Flashlight-Text, plus optional LLM rescoring; replaces the Kaldi and OpenFST pipeline of earlier baselines.
- [Neuroprosthetics-Lab/brain-to-voice-2025](https://github.com/Neuroprosthetics-Lab/brain-to-voice-2025) - Instantaneous voice synthesis from Wairagkar 2025.
- [nptl-stanford/inner_speech](https://github.com/nptl-stanford/inner_speech) - Inner-speech decoding from Kunz 2025.
- [UCSF-Chang-Lab-BRAVO/multimodal-decoding](https://github.com/UCSF-Chang-Lab-BRAVO/multimodal-decoding) - ECoG text, speech and avatar decoding from Metzger 2023.
- [ChangLabUcsf/silent_spelling](https://github.com/ChangLabUcsf/silent_spelling) - ECoG spelling from Metzger 2022.
- [cheoljun95/streaming.braindecoder](https://github.com/cheoljun95/streaming.braindecoder) - Streaming ECoG brain-to-voice decoder from Littlejohn 2025. Paper: [Nature Neuroscience 2025](https://doi.org/10.1038/s41593-025-01905-6).
- [cronelab/delayed-speech-synthesis](https://github.com/cronelab/delayed-speech-synthesis) - ECoG speech synthesis in ALS from Angrick 2024.
- [ChangLabUcsf/Brosler2026_simultaneous_decoding](https://github.com/ChangLabUcsf/Brosler2026_simultaneous_decoding) - Simultaneous speech and gesture decoding from ECoG (Brosler 2026); its training data are on Zenodo under restricted access, and the figure source data are in the repo. Paper: [Nature Neuroscience 2026](https://doi.org/10.1038/s41593-026-02446-2).

### Handwriting and typing

- [fwillett/handwritingBCI](https://github.com/fwillett/handwritingBCI) - RNN handwriting decoder from Willett 2021.
- [justin-jude/typingBCI](https://github.com/justin-jude/typingBCI) - Bimanual typing decoder from Jude 2026.

### Cursor and reach

- [fwillett/bciSim](https://github.com/fwillett/bciSim) - Closed-loop cursor BCI simulator.
- [Neuroprosthetics-Lab/BCI-cursor-control-from-speech-motor-cortex](https://github.com/Neuroprosthetics-Lab/BCI-cursor-control-from-speech-motor-cortex) - Cursor decoding from speech motor cortex (Singer-Clark 2025).

## Decoder stability and recalibration

Neural signals drift over days, so decoders degrade. These methods keep them working with little or no new labeled data.

- [cffan/CORP](https://github.com/cffan/CORP) - Continual online recalibration of a handwriting-to-text decoder using language-model pseudo-labels (Fan 2023).
- [guyhwilson/PRI-T](https://github.com/guyhwilson/PRI-T) - Unsupervised cursor-decoder recalibration (Wilson 2025).
- [guyhwilson/nonstationarities](https://github.com/guyhwilson/nonstationarities) - Analysis of long-term nonstationarities in iBCI recordings.
- [snel-repo/nomad](https://github.com/snel-repo/nomad) - NoMAD: aligns latent dynamics across days (Karpowicz 2025).
- [bmkarpowicz/fa-stable-manifolds-python](https://github.com/bmkarpowicz/fa-stable-manifolds-python) - Python port of Degenhart 2020 manifold-based stabilization.
- [limblab/adversarial_BCI](https://github.com/limblab/adversarial_BCI) - ADAN and Cycle-GAN aligners that keep a day-0 decoder working across days (Ma 2023).

## Population and foundation models

- [arsedler9/lfads-torch](https://github.com/arsedler9/lfads-torch) - PyTorch LFADS for inferring latent dynamics.
- [snel-repo/neural-data-transformers](https://github.com/snel-repo/neural-data-transformers) - Neural Data Transformer (NDT1).
- [joel99/context_general_bci](https://github.com/joel99/context_general_bci) - NDT2, multi-context pretraining for iBCI.
- [joel99/ndt3](https://github.com/joel99/ndt3) - NDT3, pretrained on about 2,000 hours of motor recordings; weights on [Hugging Face](https://huggingface.co/joel99/ndt3).
- [neuro-galaxy/torch_brain](https://github.com/neuro-galaxy/torch_brain) - POYO and POYO+ models plus data tooling.
- [neuro-galaxy/brainsets](https://github.com/neuro-galaxy/brainsets) - Download and preprocessing pipelines for neural datasets.
- [AdaptiveMotorControlLab/CEBRA](https://github.com/AdaptiveMotorControlLab/CEBRA) - Contrastive embeddings of neural and behavioral data.
- [czlwang/BrainBERT](https://github.com/czlwang/BrainBERT) - Self-supervised sEEG representation model with released weights (Wang 2023).
- [czlwang/PopulationTransformer](https://github.com/czlwang/PopulationTransformer) - Population-level sEEG representations built over per-channel embeddings (Chau 2025).

## Real-time systems

- [brandbci/brand](https://github.com/brandbci/brand) - BrainGate's real-time framework: Linux process nodes connected through Redis; an RNN decoder runs in under 8 ms from neural input to prediction. Paper: [J. Neural Eng. 2024](https://doi.org/10.1088/1741-2552/ad3b3a).
- [pitt-rnel/rtma](https://github.com/pitt-rnel/rtma) - Real-Time Messaging Architecture used for Pitt's iBCI.
- [ezmsg-org/ezmsg](https://github.com/ezmsg-org/ezmsg) - Python message-passing framework used in Johns Hopkins closed-loop speech BCI work. Paper: [Advanced Science 2023](https://doi.org/10.1002/advs.202304853).
- [bsdlab/Dareplane](https://github.com/bsdlab/Dareplane) - Modular closed-loop platform with CorTec and Alpha Omega modules.

## Acquisition and device SDKs

- [CerebusOSS/CereLink](https://github.com/CerebusOSS/CereLink) - SDK for Blackrock Cerebus, CerePlex and Gemini hardware, with a Python wrapper (pycbsdk).
- [BlackrockNeurotech/NPMK](https://github.com/BlackrockNeurotech/NPMK) - MATLAB tools for reading Blackrock files.
- [open-ephys/plugin-GUI](https://github.com/open-ephys/plugin-GUI) - Open Ephys acquisition software.
- [billkarsh/SpikeGLX](https://github.com/billkarsh/SpikeGLX) - Neuropixels acquisition.
- [Intan-Technologies/Intan-RHX](https://github.com/Intan-Technologies/Intan-RHX) - Intan recording controller software.

## Spike sorting and data standards

- [NeurodataWithoutBorders/pynwb](https://github.com/NeurodataWithoutBorders/pynwb) - Read and write NWB, the standard format on DANDI.
- [dandi/dandi-cli](https://github.com/dandi/dandi-cli) - Download from and upload to the DANDI Archive.
- [SpikeInterface/spikeinterface](https://github.com/SpikeInterface/spikeinterface) - One interface to most spike sorters and file formats.
- [MouseLand/Kilosort](https://github.com/MouseLand/Kilosort) - Widely used spike sorter.
- [NeuralEnsemble/python-neo](https://github.com/NeuralEnsemble/python-neo) - Python readers for Blackrock NSx and NEV files and most other electrophysiology formats.
- [catalystneuro/neuroconv](https://github.com/catalystneuro/neuroconv) - Converts Blackrock and other recordings to NWB.
- [cabibbz/ibci-datasets](https://github.com/cabibbz/ibci-datasets) - Readers for a growing number of the human Dryad releases (see its table) that write NWB and torch_brain files, with a Dryad download client; pre-alpha, by this list's maintainer.

## Public code from companies

Implant companies have released very little code, and none of it is a deployed decoder. These are the public repos that exist.

- [neuralinkcorp/datarepo](https://github.com/neuralinkcorp/datarepo) - Neuralink's data catalog tooling (Apache-2.0); not BCI code.
- [sciencecorp/synapse-api](https://github.com/sciencecorp/synapse-api) - Science Corp's gRPC device API, with [Python](https://github.com/sciencecorp/synapse-python) and [C++](https://github.com/sciencecorp/synapse-cpp) clients.
- [BlackrockNeurotech/Python-Utilities](https://github.com/BlackrockNeurotech/Python-Utilities) - Blackrock file readers in Python.
- [precision-neuroscience/layer7-nbme2025](https://github.com/precision-neuroscience/layer7-nbme2025) - Precision Neuroscience's paper repo: one demo analysis notebook and pickled figure data for its thin-film cortical interface, no decoder (Apache-2.0). Paper: [Nature Biomedical Engineering 2025](https://doi.org/10.1038/s41551-025-01502-9).

## Reviews

- [The speech neuroprosthesis](https://doi.org/10.1038/s41583-024-00819-9) - Silva and colleagues (Chang lab), Nature Reviews Neuroscience 2024.
- [The state of clinical trials of implantable brain-computer interfaces](https://doi.org/10.1038/s44222-024-00239-5) - Patrick-Krueger, Burkhart and Contreras-Vidal, Nature Reviews Bioengineering 2024.

## Related lists

- [NeuroTechX/awesome-bci](https://github.com/NeuroTechX/awesome-bci) - General BCI list, EEG-heavy.
- [meagmohit/EEG-Datasets](https://github.com/meagmohit/EEG-Datasets) - Public EEG datasets.
- [openlists/ElectrophysiologyData](https://github.com/openlists/ElectrophysiologyData) - Electrophysiology datasets across species.
- [mazabou/awesome-neurofm](https://github.com/mazabou/awesome-neurofm) - Neural foundation models.

## Contributing

Contributions welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

