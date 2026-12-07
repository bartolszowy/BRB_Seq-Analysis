# BRB_Seq-Analysis

Analysis of BRB-seq **Spike-In** and **Full Run** data on the WashU HTCF.

| Run type | Goal | Input | Output |
|---|---|---|---|
| **Spike-In** | Check data quality and decide the read depth (and repooling) for the full run | BRB-seq FASTQs (R1, R2) + the Alithea BRB-seq Excel template | MultiQC HTML report |
| **Full Run** | Get a low-depth snapshot of the highly expressed RNA in the dataset | BRB-seq FASTQs (R1, R2) from GTAC + the Alithea Excel template | MultiQC report, raw read counts, and raw + UMI-deduplicated counts |

See [CHANGELOG.md](CHANGELOG.md) for what changed after the HTCF upgrade to Rocky 9 (December 2026).

---

## Contents

```
scripts/
  BRB_Seq_Muegge_261113_TwoStage_noMulti.sh   per-sample demultiplex, QC, trim, align, count (array job)
  BRB_MultiQC_SpikeIn_261113.sh               combine counts + MultiQC report (spike-in)
  BRB_MultiQC_FullRun_261113.sh               combine counts + MultiQC report (full run)
  Multiplex_BRB_Align_Counts_261204.sh        STARsolo alignment + raw and UMI-deduplicated counts (full run)
parameters/
  parameters_mouse.txt                        genome, GTF, BED for mouse (GRCm38)
  parameters_human.txt                        genome, GTF, BED for human (GRCh37)
  Alithea_Parameters_File.txt                 barcode / UMI layout for the Alithea kit
```

---

## One-time setup: software environments

The HTCF compute nodes now run Rocky 9. The older spack packages in `/ref/bmlab/software/spack` are Rocky 8 builds and **no longer load**, and `/ref/rmlab` is **not mounted** on compute nodes. The scripts therefore take their tools from conda environments in `/ref/bmlab/software/envs/` and do not use spack.

| Environment | Used for | Notes |
|---|---|---|
| `brb_pipeline` | cutadapt, pigz, STAR, featureCounts, samtools, RSeQC | Already installed by the lab. Do not modify. |
| `rnaseq_reporting` | MultiQC (1.33) | Already installed by the lab. Do not modify. |
| `fastqc_0.12.1` | FastQC 0.12.1 | Create once (below) |
| `qualimap` | Qualimap 2.3 | Create once (below) |
| `r_counts` | R with `data.table` and `Matrix` (for `Mtx_to_Counts.R`) | Create once (below) |

Create the three missing environments once, from a login node. Setting `CONDA_PKGS_DIRS` keeps mamba from trying to write to the lab's shared package cache (which fails with a permissions error):

```bash
export CONDA_PKGS_DIRS=~/conda_pkgs_tmp
MAMBA=/ref/bmlab/software/miniforge3/bin/mamba

$MAMBA create -p /ref/bmlab/software/envs/fastqc_0.12.1 --override-channels -c conda-forge -c bioconda fastqc=0.12.1
$MAMBA create -p /ref/bmlab/software/envs/qualimap      --override-channels -c conda-forge -c bioconda qualimap
$MAMBA create -p /ref/bmlab/software/envs/r_counts       --override-channels -c conda-forge r-base r-data.table r-matrix
```

Test each one **on a compute node** (the login node is a different OS):

```bash
srun -c1 --mem=2G -t 10:00 bash -c 'export PATH=/ref/bmlab/software/envs/fastqc_0.12.1/bin:$PATH; fastqc --version'
srun -c1 --mem=4G -t 10:00 bash -c 'export PATH=/ref/bmlab/software/envs/qualimap/bin:$PATH; qualimap --help 2>&1 | head -3'
srun -c1 --mem=2G -t 10:00 /ref/bmlab/software/envs/r_counts/bin/Rscript -e 'for (p in c("data.table","Matrix")) cat(p, requireNamespace(p, quietly=TRUE), "\n")'
```

You do **not** need to activate any environment before running a script. Each script puts the folders it needs on `PATH` by itself.

---

## Project directory structure

Create one project directory per library. Spike-in and full run can share it.

```
PROJECT_NAME/
├── data/                         FASTQ files (or keep them in /lts and use full paths)
├── metadata/
│   ├── Mapping_File.txt                    5 columns (see below)
│   ├── Abbreviated_Mapping_File.txt        columns 1 and 3 of Mapping_File.txt (Multiplex script only)
│   ├── parameters_mouse.txt                (or parameters_human.txt)
│   └── Alithea_Parameters_File.txt         (Multiplex script only)
├── scripts/                      copy the four scripts here
├── spike_in_analysis/            created by the spike-in run
└── full_run_analysis/            created by the full run
```

Run every command from the **project directory**. All paths below are relative to it.

---

## Input files

### Parameters file (genome)

`parameters_mouse.txt` / `parameters_human.txt` is a single comma-separated line:

```
STAR_index_dir,GTF,BED,Demultiplex(TRUE/FALSE),Remove_intermediate(TRUE/FALSE)
```

Mouse example (paths must be under `/ref/bmlab/data/`, not `/ref/rmlab`):

```
/ref/bmlab/data/Mus_musculus/Ensembl/GRCm38/Sequence/STAR_2.7.6a,/ref/bmlab/data/Mus_musculus/Ensembl/GRCm38/Annotation/Genes/genes.gtf,/ref/bmlab/data/Mus_musculus/Ensembl/GRCm38/Annotation/Genes/genes.bed,TRUE,TRUE
```

Check that every path exists:

```bash
tr ',' '\n' < metadata/parameters_mouse.txt | head -3 | xargs ls -d
```

### Mapping file

The Alithea Excel template (`{Project_Name}_Alithea_BRBSEQ_Pipeline_V5B_Primerset_Template.xlsx`) has your sample names and barcodes.

1. Open the template and go to the **Mapping_File** tab.
2. Fill in these columns from the **ReverseTranscription** tab: `SampleName` and `Barcode`.
3. `Group` is optional at this stage. Use the real group if you know it, otherwise a placeholder. Every row needs a value, with no spaces.
4. Add the FASTQ paths (full paths, tab-separated). Result: **5 tab-separated columns with a header**:

   | SampleName | Group | Barcode | Index1 | Index2 |
   |---|---|---|---|---|
   | sample name (letters, numbers, `_`, `.`) | experimental group | RT barcode sequence | path to the **R1** FASTQ (barcode read) | path to the **R2** FASTQ (cDNA read) |

   Several files per sample can be given as a comma-separated list. Index1 and Index2 must list the same number of files in the same order.
5. Save as **tab-delimited text** and upload it to `metadata/`.
6. **Clean the file.** Excel adds carriage returns and trailing tabs, which makes cutadapt receive an extra empty file name (error `You provided 3 input file names, but either one or two are expected`):

   ```bash
   sed -i 's/\r$//; s/[[:space:]]*$//; /^$/d' metadata/Mapping_File.txt
   awk -F'\t' '{print NF}' metadata/Mapping_File.txt | sort | uniq -c     # every line must have 5 fields
   cat -A metadata/Mapping_File.txt | head -3                            # lines must end with ...fastq.gz$ (no ^M or ^I)
   ```

   Count the samples (lines minus 1). That number is the array size `N` below.
7. Full run, UMI-deduplicated counts only: make the 2-column abbreviated file:

   ```bash
   cut -f1,3 metadata/Mapping_File.txt > metadata/Abbreviated_Mapping_File.txt
   ```

### Alithea parameters file (barcode / UMI layout)

`Alithea_Parameters_File.txt` has a header and one tab-separated line. For the Alithea kit: `CB_START=1, CB_LEN=14, UMI_START=15, UMI_LEN=14`. Other kits use other values (Prime-Seq: 1, 12, 13, 16; Tripp BRB: 1, 16, 17, 10).

---

## Spike-In workflow

**Goal:** a QC report to calculate repooling and read depth for the full run.

### Step 1. Per-sample processing (array job)

`BRB_Seq_Muegge_261113_TwoStage_noMulti.sh` processes each sample in the mapping file:

1. Demultiplexes with cutadapt (RT barcode)
2. FastQC on the demultiplexed reads
3. Removes adapters and polyA with cutadapt
4. FastQC on the trimmed reads
5. Aligns to the genome with STAR
6. Counts with Subread featureCounts
7. QC with RSeQC and Qualimap

```bash
sbatch --array=1-N%20 scripts/BRB_Seq_Muegge_261113_TwoStage_noMulti.sh \
    spike_in_analysis/ metadata/Mapping_File.txt metadata/parameters_mouse.txt
```

Replace `N` with the number of samples. `%20` is how many run at the same time.

Test one sample first (`--array=1`) and check the first minutes of its `.err` file.

### Step 2. Check that every task finished

```bash
sacct -j JOBID --format=JobID,State,ExitCode,Elapsed | grep -v "COMPLETED\|\.batch\|\.extern"   # header only
ls spike_in_analysis/STAR/*Log.final.out | wc -l                 # = N
ls spike_in_analysis/FeatureCounts/*RMatrix.txt | wc -l           # = N
ls spike_in_analysis/fastqc/*fastqc.zip | wc -l                   # = 2 x N
grep -il "error\|not found\|No such" BRB_SEQ_JOBID_*.err          # nothing important
```

Re-run any failed samples by number (for example `--array=7,12`).

### Step 3. MultiQC report

`BRB_MultiQC_SpikeIn_261113.sh` combines the featureCounts and log files into one matrix each and builds the MultiQC HTML report. `REMOVE_FLAG="TRUE"` deletes the intermediate QC files afterwards. Set it to `FALSE` for a first run or debugging.

```bash
sbatch --dependency=afterok:JOBID scripts/BRB_MultiQC_SpikeIn_261113.sh spike_in_analysis/ LIBRARY_NAME
```

`JOBID` is the array job from Step 1, so it starts only if every task succeeded. Leave out `--dependency` to run it by hand once the checks pass.

Output in `spike_in_analysis/MultiQC/`: `LIBRARY_NAME_QCReport.html` and `MultiQC_Report.log.txt`.

### Step 4. Decide the read depth for the full run

1. Open the MultiQC HTML report.
2. Copy the table into `Evenness_Repooling_Template_2025_1017.xlsx`.
3. Use the spreadsheet to calculate the recommended read depth.
4. Send the values to Brian to discuss repooling.

---

## Full Run workflow

**Outputs:** QC report, raw read counts per sample (two-stage script) and raw + UMI-deduplicated counts (Multiplex script).

Which script gives what:

| Script | Reads used | Counts |
|---|---|---|
| `BRB_Seq_..._TwoStage_noMulti.sh` | R1 (barcode) and R2 (cDNA); UMI is **not** used | raw read counts, plus QC |
| `Multiplex_BRB_Align_Counts_261204.sh` | R1 (barcode + UMI) and R2 | raw and **UMI-deduplicated** counts |

### Step 1. Mapping file and parameters

Follow "Input files" above. The Index1 and Index2 columns point to the combined R1 and R2 files from the sequencing core (for example `.../SR013290/..._R1_001.fastq.gz`).

### Step 2. Per-sample processing and QC (array job)

```bash
sbatch --array=1-N%20 scripts/BRB_Seq_Muegge_261113_TwoStage_noMulti.sh \
    full_run_analysis/ metadata/Mapping_File.txt metadata/parameters_mouse.txt
```

Every task reads the full R1 and R2 files (often 60 to 80 GB each) to find its barcode, so each one takes a long time. Test with `--array=1` first, then lower the concurrency if the file system is slow. If tasks end in `TIMEOUT`, resubmit with `--time=...`.

Check the results exactly as in Spike-In Step 2 (use `full_run_analysis/`). Also look for the RSeQC and Qualimap folders (`RSeQC/*bam_stats_out.txt`, `Qualimap/*/`), which are present for every sample.

### Step 3. MultiQC report

```bash
sbatch --dependency=afterok:JOBID scripts/BRB_MultiQC_FullRun_261113.sh full_run_analysis/ LIBRARY_NAME
```

Output: `full_run_analysis/MultiQC/LIBRARY_NAME_QCReport.html`, plus the combined count matrix `full_run_analysis/LIBRARY_NAME_Full_Run_FeatureCounts.txt`. This report includes the RSeQC and Qualimap sections.

### Step 4. Raw and UMI-deduplicated counts (single job)

`Multiplex_BRB_Align_Counts_261204.sh` trims adapters and polyA from both reads with cutadapt, aligns with STARsolo using the barcode and UMI positions, and writes raw and deduplicated count matrices with `Mtx_to_Counts.R`.

Inputs:

1. `Abbreviated_Mapping_File.txt` (SampleName, Barcode, with header)
2. `Alithea_Parameters_File.txt`
3. Species: `mouse` or `human`
4. Full paths to the R1 and R2 FASTQ files

```bash
sbatch --time=48:00:00 scripts/Multiplex_BRB_Align_Counts_261204.sh \
    multiplex_analysis/ PROJECT_STEM \
    metadata/Abbreviated_Mapping_File.txt metadata/Alithea_Parameters_File.txt mouse \
    /path/to/R1.fastq.gz /path/to/R2.fastq.gz
```

Adjust `--time` to your cluster's limits. This is one job, not an array, and it makes large temporary files, so make sure there is enough scratch space.

The script checks its inputs, parameters and R packages first and stops within seconds if something is wrong. Look at `multiplex_analysis/PROJECT_STEM_Log.txt` within the first minute. It should show the barcode and UMI values (1, 14, 15, 14) and the tool versions.

Output: `multiplex_analysis/Counts_Files/` (raw and deduplicated count matrices).

---

## Troubleshooting

| Message | Cause and fix |
|---|---|
| `No compilers for operating system rocky8 satisfy spec gcc@8.5.0` | A script still loads a Rocky 8 spack package. Use the conda environments (see setup above). |
| `/ref/rmlab/.../spack: No such file or directory` | `/ref/rmlab` is not mounted on compute nodes. Do not use rmlab paths. |
| `could not open genome file .../genomeParameters.txt` (STAR) | Wrong path in the parameters file. Use `/ref/bmlab/data/...` and check it with `ls`. |
| `You provided 3 input file names, but either one or two are expected` (cutadapt) | Mapping file has trailing tabs or `\r`. Clean it as shown above. |
| `Can't locate FindBin.pm` (fastqc) | fastqc was run without the `fastqc_0.12.1` env on `PATH`. The scripts do this themselves, so check that the script was copied correctly. |
| `cannot set permissions ... /ref/bmlab/software/pkgs/cache` (mamba) | `export CONDA_PKGS_DIRS=~/conda_pkgs_tmp` before `mamba create`. |
| `ERROR: R packages data.table/Matrix not available` (Multiplex) | The `r_counts` env is missing, or another env's `Rscript` is first on `PATH`. |
| `ERROR: cannot read input file` / blank barcode and UMI values (Multiplex) | Wrong path to the mapping or parameters file. Check the first lines of the `.out` and log files. |
| `GLIBC_2.34 not found`, `libcrypt.so.2 not found` | You ran a Rocky 9 tool on the login node. Test on a compute node with `srun`. |
| Tasks in `TIMEOUT` or `OUT_OF_MEMORY` | Resubmit with a longer `--time` or more `--mem`. |

Tool versions are newer than in earlier runs (for example cutadapt 5.2, STAR 2.7.11b, featureCounts 2.1.1, MultiQC 1.33). Every run's log files record the versions used.

---

## Useful commands on HTCF

```bash
squeue -u yourWUSTLkey                                      # your running and queued jobs
sacct -j JOBID --format=JobID,State,ExitCode,Elapsed        # how a job finished
scancel JOBID                                               # cancel a job
tail -30 $(ls -t BRB_SEQ_*.err | head -1)                   # most recent error log
srun -c1 --mem=2G -t 10:00 --pty bash                       # interactive compute node (Rocky 9)
```
