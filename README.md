## Filip Rusiecki
 
Engineer working on machine learning for physical and infrastructure
systems — medical imaging, traffic control, and high-performance computing.
Currently working on formal verification (Lean 4) of memory bounds in the CUDA
kernels of llama.cpp.
 
MSc Computational Engineering (HPC · AI · Big Data), ICM University
of Warsaw (2025) · BEng Aerospace Engineering, Warsaw University of
Technology (2022)
 
---
 
### Current research
 
**[lean-gpu-lab](https://github.com/RusieckiFilip/lean-gpu-lab)** — proving memory bounds
of the llama.cpp CUDA kernels in Lean 4 and checking them on the GPU, with a focus on
consumer Blackwell (RTX 50, sm_120). llama.cpp keeps fixing out-of-bounds reads and 32-bit
offset overflows in its quantized matrix-multiplication kernels, one kernel at a time, and its
largest test shapes are disabled because they need up to 45 GB of memory. The question: can
the bounds be proved for every shape at once, and can the proofs point at the shapes the tests
miss?
 
- **First result.** A Lean model of the output offset fixed in llama.cpp #32374: the old
  32-bit expression provably overflows on the upstream test shape (with a concrete
  counterexample), and the 64-bit one is exact for every 2D output whose column index and row
  count fit in `int`.
- **Proofs on the three standard axioms only**, re-checked by the Lean kernel and by two
  checkers that share no code with it (nanoda, con-leche); no `sorry`, no `native_decide`.
- **The model is tested against the code, not trusted:** a differential test against the C++
  expressions copied from both commits, on 21,796 inputs.
- Early stage: the GPU runs come next — reproducing #32374 and #33136 on an RTX 5080 Laptop
  under compute-sanitizer, then a bounds theorem for the NVFP4 scale buffer.
 
**[rltraffic](https://github.com/RusieckiFilip/rltraffic)** — offline reinforcement
learning for traffic signal control, supervised by Paweł Gora. Its subject is the Decision
Transformer, measured against behaviour cloning, return-filtered behaviour cloning and IQL
trained on the same logged data, along three questions: data quality, transfer from CityFlow
to SUMO, and context length. The question behind them: when an offline method performs well,
is that the method, or the data it learned from? Policies are trained entirely from logged
trajectories, with no online exploration.
 
The work is **pre-registered** — hypotheses, primary metric, decision rules and equivalence
margins were committed and git-tagged before any corpus was collected or any model trained
(with an external [Zenodo timestamp](https://zenodo.org/records/21968773)), including what
gets published under each outcome, negative results included. Every later amendment is dated,
tagged and states which results had already been seen when it was written. The experiments
for the first paper are complete; the paper is in preparation.
 
**[bnnr](https://github.com/bnnr-team/bnnr)** — contributor. The library is by the bnnr
team; my contribution is the benchmarking and evaluation work.
 
I designed and ran two studies — a from-scratch grand benchmark on Imagewoof and
**SpuriousBench**, a purpose-built spurious-correlation repair benchmark on Waterbirds —
totalling 190 matrix runs plus follow-ups, under a frozen statistical contract (paired
Wilcoxon on identical seeds, Holm within family, bootstrap CIs).
 
The headline result is a null, and it is about the library's own flagship feature:
 
- **XAI-guided candidate selection is indistinguishable from random selection.** Median
  Δ = −0.11 pp (p = 0.945) on Imagewoof from scratch; consistently non-significant across
  three protocols, two datasets and two regimes at n = 10.
- **The null has a mechanism.** Reading the source, `selection_mode="xai"` is not
  saliency-guided at all — it is a greedy argmax over validation accuracy. On Waterbirds
  that criterion sits at 97% while the objective it is meant to serve sits at 59%.
- **The candidates are not rankable by one number.** ICD and AICD are opposite operations
  on model attention and trade off: ICD wins worst-group accuracy, AICD wins all three
  mask-grounded faithfulness metrics (complete separation on EBPG, Cliff's δ = −1.00).
- **OptiCAM is batch-size dependent by construction**, with an analytic root cause in how
  Adam scales the update. This affects every batched user of that explainer, not just this
  benchmark.
- **The apparent deficit against plain baselines was arithmetic**, not method — matching
  deployed epochs closes the Imagewoof gap from 4.46 pp to 0.09 pp.
 
SpuriousBench diagnoses a shortcut-broken model through a pre-registered gate before
attempting repair, so a model that is not actually broken is reported as such rather than
quietly "fixed". It reproduces the canonical broken ERM model from Sagawa et al. to within
a point on both axes.
 
---
 
### Selected work
 
| | |
|---|---|
| **[Master's thesis](https://github.com/RusieckiFilip/Praca_Magisterska)** | Multi-task 3D CNN detecting lung nodules in CT and classifying malignancy. End-to-end from DICOM to detection on full scans; 0.90 recall on a patient-level held-out test set. `PyTorch` `pylidc` `SimpleITK` |
| **[Alcohol market analysis](https://github.com/RusieckiFilip/Inzynieria_Obliczeniowa_UW/tree/main/ALCOHOL_MARKET)** | Why does Poland, where only 1.6% drink daily, out-consume Portugal at 20.7%? Consumption, pricing and affordability across Poland and Europe, from GUS, Eurostat, KCPU and WHO data. 23 figures including choropleth maps. `pandas` `matplotlib` `GeoPandas` |
| **[Parallel computing](https://github.com/RusieckiFilip/Inzynieria_Obliczeniowa_UW/tree/main/PARALLEL_COMPUTING)** | Jacobi heat-equation solver in OpenMP, MPI and hybrid, benchmarked on a cluster to 256 processes — 25 minutes down to 13 seconds. Row decomposition and non-blocking halo exchange derived by hand and verified to the row. `C` `MPI` `OpenMP` `SLURM` |
| **[ATC_ICM](https://github.com/RusieckiFilip/ATC_ICM)** | Flight trajectory calculation and analysis, with PAŻP, EUROCONTROL and INDRA. |
 
---
 
### Working with
 
`Python` · `PyTorch` · `C/C++` · `CUDA` · `Lean 4` · `MPI` · `OpenMP` · `pandas` ·
`NumPy` · `SciPy` · `GeoPandas` · `matplotlib` · `Git` · `SLURM`
 
Interested in reproducible research practice: pre-registration, frozen data and
statistical contracts, machine-checked proofs, and reporting what the numbers actually
support — including when the answer is a null.
 
---
 
### Contact
 
[LinkedIn](ADD_YOUR_LINKEDIN_URL) · [email](mailto:ADD_YOUR_EMAIL)
 
