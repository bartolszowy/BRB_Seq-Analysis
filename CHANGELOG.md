# Changelog

## 2026-12-07 - Restore BRB-seq pipelines after HTCF system upgrade (Rocky 8 -> Rocky 9)

### Why
After the HTCF upgrade, the pipelines stopped working on the compute nodes:

- `/ref/rmlab` is not mounted on compute nodes, so the hardcoded rmlab spack path for fastqc (`/ref/rmlab/software/spack-0.22/bin/spack`) failed.
- The parameters files pointed to `/ref/rmlab/data/references/...`, but the genomes live in `/ref/bmlab/data/...`, so STAR could not open the genome.
- Compute nodes are now Rocky 9. The spack packages in bmlab (cutadapt, pigz, STAR, subread, samtools, RSeQC, Qualimap, py-multiqc) are Rocky 8 builds (`gcc@8.5.0`) and fail to load with `No compilers for operating system rocky8 satisfy spec gcc@8.5.0`, including when loaded by hash.
- The bmlab spack (0.19) cannot build new packages on the new OS (`CompilerAccessError`: `gcc@8.5.0` missing), so installing fastqc 0.12.1 into bmlab spack is not possible without reconfiguring the shared spack. Nothing in the existing bmlab spack was changed.

### New conda environments (added under `/ref/bmlab/software/envs/`, nothing existing modified)
| Env | Purpose |
|---|---|
| `fastqc_0.12.1` | fastqc 0.12.1 (bundles its own perl and Java) |
| `qualimap` | Qualimap 2.3 (bundles Java and R) |
| `r_counts` | R with `data.table` and `Matrix`, for `Mtx_to_Counts.R` |

Existing envs now also used: `brb_pipeline` (cutadapt 5.2, STAR 2.7.11b, featureCounts 2.1.1, samtools 1.23.1, RSeQC 5.0.4, pigz 2.8) and `rnaseq_reporting` (MultiQC 1.33).

### Changed files

**`parameters_mouse.txt`, `parameters_human.txt`**
- `/ref/rmlab/data/references/...` -> `/ref/bmlab/data/...` (STAR index, GTF, BED). All paths verified to exist.

**`BRB_Seq_Muegge_261113_TwoStage_noMulti.sh`** (was `..._241112_...`)
- fastqc: replaced the four hardcoded rmlab `spack load/unload` lines with a temporary `PATH` prepend of `envs/fastqc_0.12.1/bin` (restored after each fastqc call).
- cutadapt, pigz, STAR, subread, samtools, RSeQC: spack load/unload lines commented out; `envs/brb_pipeline/bin` is put on `PATH` once after argument parsing.
- Qualimap: `PATH` prepend of `envs/qualimap/bin` around the Qualimap call only.
- Updated the change-log comment at the top of the script.

**`BRB_MultiQC_FullRun_261113.sh`** (was `..._240116.sh`)
- fastqc version line: spack load replaced with `PATH` prepend of `envs/fastqc_0.12.1/bin`; fixed `2>1` -> `2>&1`.
- MultiQC: `spack load py-multiqc@1.13` replaced with `PATH` prepend of `envs/rnaseq_reporting/bin` (MultiQC 1.33).
- Config file names inside the script (`multiqc_config_fullrun_240116.yaml`) intentionally unchanged: they are the real file names in `/ref/bmlab/software/BRB-Seq/`.

**`BRB_MultiQC_SpikeIn_261113.sh`** (was `..._240116.sh`)
- Renamed only. It has the same `spack load py-multiqc@1.13` line and still needs the same MultiQC `PATH` change as the FullRun script before it will run on Rocky 9.

**`Multiplex_BRB_Align_Counts_261204.sh`** (was `..._240125.sh`)
- spack loads/unloads for cutadapt, pigz, STAR and R replaced by `PATH` entries: `r_counts` first (so its `Rscript` wins over the one in `brb_pipeline`, which lacks `data.table`), then `brb_pipeline`.
- Fail-fast checks before any long step: all four input files readable; the four barcode/UMI parameters are numbers; `data.table` and `Matrix` load in R; cutadapt, pigz and STAR are on `PATH`.
- Fixed `star --version` -> `STAR --version`; removed a stray `)` in the polyA grep; joined a broken line continuation in the temp-file `rm`; commented out the old `R_LIBS_SITE` path.
- Updated usage text and change-log comment.

### Documentation
- README rewritten: updated script names, environment setup, mapping file format (5 columns, cleaning steps), which script produces which counts, step-by-step checks and a troubleshooting table.

### Notes
- Tool versions are now much newer than before (e.g. cutadapt 2.10 -> 5.2, STAR 2.7.6a -> 2.7.11b, featureCounts 2.0.2 -> 2.1.1, MultiQC 1.13 -> 1.33). Versions are recorded in each run's log files. Results from runs before and after this change may differ slightly.
- The MultiQC configs were written for MultiQC 1.13. Check that the first 1.33 report has all expected sections (FastQC, STAR, featureCounts, RSeQC, Qualimap).
- Mapping files must be plain tab-delimited text with Unix line endings. A mapping file re-saved from Excel (trailing tabs plus `\r`) makes cutadapt receive an extra empty file name. Clean with `sed -i 's/\r$//; s/[[:space:]]*$//; /^$/d' <file>`.
- The two-stage script (`BRB_Seq_*`) produces raw read counts only (no UMI). UMI-deduplicated counts come from `Multiplex_BRB_Align_Counts_*`, which needs a 2-column mapping file (SampleName, RT barcode) and the 4-column Alithea parameters file (CB start/length, UMI start/length = 1, 14, 15, 14).

### Status
- Verified on compute nodes: fastqc 0.12.1 env, brb_pipeline tool versions, rnaseq_reporting MultiQC 1.33, Qualimap env.
- The full-run two-stage job was run with these changes. Its MultiQC report and count matrix still need to be checked before tagging. The earlier spike-in run predates the brb_pipeline and Qualimap changes (it ran with the spack tools), so it was not run with this exact version.
- `Multiplex_BRB_Align_Counts_261204.sh` has started successfully (log shows correct barcode/UMI values and cutadapt 5.2) but had not finished at the time of writing, so its dedup count output is untested.
- `BRB_MultiQC_SpikeIn_261113.sh` has the MultiQC `PATH` change but has not yet been run with MultiQC 1.33 on a Rocky 9 node.
- Open: ask HTCF to rebuild the bmlab spack for Rocky 9, or keep the env creation commands in the README as the supported setup.
