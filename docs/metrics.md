# Runtime and accuracy metrics for all release models

## Setup

The runtime and accuracy reported in this page are generated using
`n2-standard-96` GCP instances, which have the following configuration:

```bash
GCP instance type: n2-standard-96
CPUs: 96-core (vCPU)
Memory: 384GiB
GPUs: 0
```

Details of metrics can be found here:

*   [Sample sheet](https://storage.googleapis.com/deepvariant/deepsomatic-case-study-outputs/1.11.0/deepsomatic_case_study_summaries/sample_sheet.yaml)
*   [Runtime summary report](https://storage.googleapis.com/deepvariant/deepsomatic-case-study-outputs/1.11.0/deepsomatic_case_study_summaries/runtimes.md)
*   [Accuracy summary report](https://storage.googleapis.com/deepvariant/deepsomatic-case-study-outputs/1.11.0/deepsomatic_case_study_summaries/aardvark.summary.md)

Sample sheet contains details of the input files used to generate this report.

Note: Each model type uses different coverages.

### Evaluation methodology

Starting with v1.11.0, somatic accuracy is evaluated at the haplotype/event
level (`GT` comparison across `Snv`, `Insertion`, `Deletion`, and `JointIndel`)
using [Aardvark](https://github.com/PacificBiosciences/aardvark)
(`quay.io/biocontainers/aardvark:0.10.5--h4349ce8_0`) after normalizing somatic
PASS calls with `prepare_somatic_aardvark`:

*   **GIAB `HG008` NIST v0.4 whole-genome benchmarks** (`wgs-hg008`,
    `pacbio-hg008`, `ont-hg008`, and `wgs-tumor-only-hg008`,
    `pacbio-tumor-only-hg008`, `ont-tumor-only-hg008`): evaluated on the
    unmodified NIST v0.4 benchmark BED
    (`HG008-T_somatic_smvar_benchmark_v0.4_GRCh38_all.bed`) and truth VCF
    (`HG008-T_somatic_smvar_benchmark_v0.4_GRCh38_tumorvariants.vcf.gz`).
    Because `all.bed` is unmasked, it includes many somatic indels in long
    homopolymers and tandem repeats; see the
    [DeepSomatic 1.11 blog post](https://google.github.io/deepvariant/posts/2026-12-01-deepsomatic-v1-11-learning-from-hg008/)
    and the
    [`ont-hg008` per-homopolymer results](https://storage.googleapis.com/deepvariant/deepsomatic-case-study-outputs/1.11.0/ont-hg008/ont-hg008_HG008_tumor.aardvark.hp.tsv).
*   **SEQC2 `HCC1395` exome benchmarks** (`wes`, `ffpe-wes`, and tumor-only
    counterparts): evaluated with carried-over v1.10.0 exome models on the
    unmodified `High-Confidence_Regions_v1.2.bed` intersected with
    `seqc2_hg38.exome_regions.bed`.
*   **SEQC2 `HCC1395` whole-genome benchmarks** (`wgs`, `pacbio`, `ont`,
    `ffpe-wgs`, and tumor-only counterparts): evaluated on the repeat-curated
    confident regions BED
    (`High-Confidence_Regions_v1.2.curated_hp14_tr15_slop3.bed`), which masks
    reference homopolymers >=14 bp and tandem repeats >=15 bp (+/-3 bp padding),
    retaining 98.15% of the original high-confidence bases. `ffpe-wgs` and
    `ffpe-wgs-tumor-only` use carried-over v1.10.0 models.
*   **Tumor-only Panel of Normals (PoN) and purity settings**: All tumor-only
    benchmarks run with `--use_default_pon_filtering=true` using the bundled
    GRCh38 PoN (`PON_gnomad_1000g_CoLoRSdb.GRCh38.vcf.gz`) at the default
    `--pon_min_af=0.0001`. The PoN combines gnomAD v4.1 Genomes, CoLoRSdb
    v1.1.0, and the 1000 Genomes Project v3 NYGC 30x callset, with somatic,
    oncogenic, and pathogenic NCBI ClinVar alleles excluded (see the
    [dataset attributions](https://github.com/google/deepsomatic/blob/r1.11/README.md#panel-of-normals-dataset-attributions)
    in the README). Retrained whole-genome tumor-only models (`wgs-tumor-only*`,
    `pacbio-tumor-only*`, `ont-tumor-only*`) also set
    `--somatic_min_prob_ratio=0.2` because `HG008` and `HCC1395` are high-purity
    cell lines.

> **Note on comparison with v1.10.0:** v1.11.0 changes the SEQC2 whole-genome
> confident regions (repeat-masked), the training data (adds `HG008` and
> simulated tumor purities), and the evaluation tool (`som.py` to Aardvark), so
> SEQC2 whole-genome numbers are not directly comparable with v1.10.0. See the
> [DeepSomatic 1.11 blog post](https://google.github.io/deepvariant/posts/2026-12-01-deepsomatic-v1-11-learning-from-hg008/)
> for details.

## Accuracy

### Tumor-normal accuracy

<!-- mdformat: keep-sorted start -->

Model type   | sample  | Type       | TRUTH.TOTAL | TRUTH.TP | TRUTH.FN | QUERY.TOTAL | QUERY.FP | Recall   | Precision | F1_Score
:----------- | :------ | :--------- | ----------: | -------: | -------: | ----------: | -------: | -------: | --------: | -------:
wgs-hg008    | HG008   | Snv        |        9342 |     8927 |      415 |        9379 |      452 | 0.955577 |  0.951807 | 0.953688
wgs-hg008    | HG008   | JointIndel |        8659 |     6334 |     2325 |        6718 |      384 | 0.731493 |  0.942840 | 0.823828
pacbio-hg008 | HG008   | Snv        |        9342 |     9087 |      255 |        9848 |      764 | 0.972704 |  0.922421 | 0.946895
pacbio-hg008 | HG008   | JointIndel |        8659 |     7040 |     1619 |        7942 |      899 | 0.813027 |  0.886804 | 0.848315
ont-hg008    | HG008   | Snv        |        9342 |     8876 |      466 |        9449 |      574 | 0.950118 |  0.939253 | 0.944654
ont-hg008    | HG008   | JointIndel |        8659 |     2356 |     6303 |        3204 |      847 | 0.272087 |  0.735643 | 0.397247
wgs          | HCC1395 | Snv        |       38835 |    37138 |     1697 |       37849 |      711 | 0.956302 |  0.981215 | 0.968598
wgs          | HCC1395 | JointIndel |        1480 |     1383 |       97 |        1474 |       91 | 0.934459 |  0.938263 | 0.936357
wes          | HCC1395 | Snv        |        1159 |     1094 |       65 |        1104 |       10 | 0.943917 |  0.990942 | 0.966858
wes          | HCC1395 | JointIndel |          41 |       36 |        5 |          37 |        1 | 0.878049 |  0.972973 | 0.923077
pacbio       | HCC1395 | Snv        |       38835 |    37182 |     1653 |       39708 |     2526 | 0.957435 |  0.936386 | 0.946793
pacbio       | HCC1395 | JointIndel |        1480 |     1294 |      186 |        1738 |      444 | 0.874324 |  0.744534 | 0.804226
ont          | HCC1395 | Snv        |       38835 |    30775 |     8060 |       35433 |     4658 | 0.792455 |  0.868541 | 0.828755
ont          | HCC1395 | JointIndel |        1480 |     1004 |      476 |        1484 |      480 | 0.678378 |  0.676550 | 0.677463
ffpe-wgs     | HCC1395 | Snv        |       38835 |    31764 |     7071 |       33611 |     1850 | 0.817922 |  0.944958 | 0.876863
ffpe-wgs     | HCC1395 | JointIndel |        1480 |     1156 |      324 |        1321 |      163 | 0.781081 |  0.876609 | 0.826092
ffpe-wes     | HCC1395 | Snv        |        1159 |      956 |      203 |         990 |       34 | 0.824849 |  0.965657 | 0.889716
ffpe-wes     | HCC1395 | JointIndel |          41 |       35 |        6 |          40 |        5 | 0.853659 |  0.875000 | 0.864198

<!-- mdformat: keep-sorted end -->

### Tumor-only accuracy

<!-- mdformat: keep-sorted start -->

Model type              | sample  | Type       | TRUTH.TOTAL | TRUTH.TP | TRUTH.FN | QUERY.TOTAL | QUERY.FP | Recall   | Precision | F1_Score
:---------------------- | :------ | :--------- | ----------: | -------: | -------: | ----------: | -------: | -------: | --------: | -------:
wgs-tumor-only-hg008    | HG008   | Snv        |        9342 |     7917 |     1425 |       16775 |     8858 | 0.847463 |  0.471952 | 0.606272
wgs-tumor-only-hg008    | HG008   | JointIndel |        8659 |     1356 |     7303 |        3739 |     2383 | 0.156600 |  0.362664 | 0.218745
pacbio-tumor-only-hg008 | HG008   | Snv        |        9342 |     7951 |     1391 |       20058 |    12107 | 0.851103 |  0.396400 | 0.540884
pacbio-tumor-only-hg008 | HG008   | JointIndel |        8659 |     1143 |     7516 |        3865 |     2722 | 0.132001 |  0.295731 | 0.182530
ont-tumor-only-hg008    | HG008   | Snv        |        9342 |     4968 |     4374 |       10819 |     5851 | 0.531792 |  0.459192 | 0.492833
ont-tumor-only-hg008    | HG008   | JointIndel |        8659 |      679 |     7980 |        3701 |     3022 | 0.078416 |  0.183464 | 0.109871
wgs-tumor-only          | HCC1395 | Snv        |       38835 |    35083 |     3752 |       41533 |     6450 | 0.903386 |  0.844702 | 0.873059
wgs-tumor-only          | HCC1395 | JointIndel |        1480 |     1211 |      269 |        1508 |      297 | 0.818243 |  0.803050 | 0.810576
wes-tumor-only          | HCC1395 | Snv        |        1159 |      951 |      208 |         963 |       12 | 0.820535 |  0.987539 | 0.896324
wes-tumor-only          | HCC1395 | JointIndel |          41 |       35 |        6 |          37 |        2 | 0.853659 |  0.945946 | 0.897436
pacbio-tumor-only       | HCC1395 | Snv        |       38835 |    35269 |     3566 |       45439 |    10170 | 0.908176 |  0.776183 | 0.837008
pacbio-tumor-only       | HCC1395 | JointIndel |        1480 |     1124 |      356 |        2179 |     1055 | 0.759459 |  0.515833 | 0.614376
ont-tumor-only          | HCC1395 | Snv        |       38835 |    25769 |    13066 |       34838 |     9069 | 0.663551 |  0.739681 | 0.699551
ont-tumor-only          | HCC1395 | JointIndel |        1480 |      844 |      636 |        2125 |     1281 | 0.570270 |  0.397176 | 0.468239
ffpe-wgs-tumor-only     | HCC1395 | Snv        |       38835 |    30048 |     8787 |       34580 |     4532 | 0.773735 |  0.868942 | 0.818579
ffpe-wgs-tumor-only     | HCC1395 | JointIndel |        1480 |     1022 |      458 |        1214 |      192 | 0.690541 |  0.841845 | 0.758723
ffpe-wes-tumor-only     | HCC1395 | Snv        |        1159 |      929 |      230 |        1124 |      195 | 0.801553 |  0.826512 | 0.813841
ffpe-wes-tumor-only     | HCC1395 | JointIndel |          41 |       36 |        5 |          74 |       38 | 0.878049 |  0.486486 | 0.626087

<!-- mdformat: keep-sorted end -->

## Runtime

Each case study was run 5 times and the runtimes were averaged.

### Total runtime only

Model type              | sample  | stage | mean runtime | total_runs
:---------------------- | :------ | :---- | :----------- | ---------:
wgs-hg008               | HG008   | total | 4h 52m 55s   |          5
pacbio-hg008            | HG008   | total | 2h 17m 9s    |          5
ont-hg008               | HG008   | total | 2h 20m 42s   |          5
wgs                     | HCC1395 | total | 1h 42m 1s    |          5
wes                     | HCC1395 | total | 9m 18s       |          5
pacbio                  | HCC1395 | total | 2h 5m 33s    |          5
ont                     | HCC1395 | total | 1h 44m 33s   |          5
ffpe-wgs                | HCC1395 | total | 4h 55m 46s   |          5
ffpe-wes                | HCC1395 | total | 14m 58s      |          5
wgs-tumor-only-hg008    | HG008   | total | 3h 32m 36s   |          5
pacbio-tumor-only-hg008 | HG008   | total | 2h 6m 9s     |          5
ont-tumor-only-hg008    | HG008   | total | 2h 7m 20s    |          5
wgs-tumor-only          | HCC1395 | total | 1h 20m 52s   |          5
wes-tumor-only          | HCC1395 | total | 4m 47s       |          5
pacbio-tumor-only       | HCC1395 | total | 1h 58m 10s   |          5
ont-tumor-only          | HCC1395 | total | 2h 10m 54s   |          5
ffpe-wgs-tumor-only     | HCC1395 | total | 1h 51m 51s   |          5
ffpe-wes-tumor-only     | HCC1395 | total | 5m 34s       |          5

### Detailed runtime

<!-- mdformat: keep-sorted start -->

Model type              | sample  | stage                | mean runtime | total_runs
:---------------------- | :------ | :------------------- | :----------- | ---------:
wgs-hg008               | HG008   | make_examples        | 2h 37m 25s   |          5
wgs-hg008               | HG008   | call_variants        | 2h 12m 3s    |          5
wgs-hg008               | HG008   | postprocess_variants | 3m 26s       |          5
wgs-hg008               | HG008   | total                | 4h 52m 55s   |          5
pacbio-hg008            | HG008   | make_examples        | 1h 3m 25s    |          5
pacbio-hg008            | HG008   | call_variants        | 1h 12m 8s    |          5
pacbio-hg008            | HG008   | postprocess_variants | 1m 35s       |          5
pacbio-hg008            | HG008   | total                | 2h 17m 9s    |          5
ont-hg008               | HG008   | make_examples        | 1h 6m 31s    |          5
ont-hg008               | HG008   | call_variants        | 1h 11m 55s   |          5
ont-hg008               | HG008   | postprocess_variants | 2m 15s       |          5
ont-hg008               | HG008   | total                | 2h 20m 42s   |          5
wgs                     | HCC1395 | make_examples        | 44m 23s      |          5
wgs                     | HCC1395 | call_variants        | 56m 54s      |          5
wgs                     | HCC1395 | postprocess_variants | 44s          |          5
wgs                     | HCC1395 | total                | 1h 42m 1s    |          5
wes                     | HCC1395 | make_examples        | 6m 34s       |          5
wes                     | HCC1395 | call_variants        | 2m 38s       |          5
wes                     | HCC1395 | postprocess_variants | 5s           |          5
wes                     | HCC1395 | total                | 9m 18s       |          5
pacbio                  | HCC1395 | make_examples        | 49m 19s      |          5
pacbio                  | HCC1395 | call_variants        | 1h 14m 41s   |          5
pacbio                  | HCC1395 | postprocess_variants | 1m 33s       |          5
pacbio                  | HCC1395 | total                | 2h 5m 33s    |          5
ont                     | HCC1395 | make_examples        | 35m 44s      |          5
ont                     | HCC1395 | call_variants        | 1h 6m 37s    |          5
ont                     | HCC1395 | postprocess_variants | 2m 11s       |          5
ont                     | HCC1395 | total                | 1h 44m 33s   |          5
ffpe-wgs                | HCC1395 | make_examples        | 1h 24m 55s   |          5
ffpe-wgs                | HCC1395 | call_variants        | 3h 29m 2s    |          5
ffpe-wgs                | HCC1395 | postprocess_variants | 1m 48s       |          5
ffpe-wgs                | HCC1395 | total                | 4h 55m 46s   |          5
ffpe-wes                | HCC1395 | make_examples        | 11m 14s      |          5
ffpe-wes                | HCC1395 | call_variants        | 3m 37s       |          5
ffpe-wes                | HCC1395 | postprocess_variants | 6s           |          5
ffpe-wes                | HCC1395 | total                | 14m 58s      |          5
wgs-tumor-only-hg008    | HG008   | make_examples        | 1h 15m 22s   |          5
wgs-tumor-only-hg008    | HG008   | call_variants        | 2h 15m       |          5
wgs-tumor-only-hg008    | HG008   | postprocess_variants | 2m 12s       |          5
wgs-tumor-only-hg008    | HG008   | total                | 3h 32m 36s   |          5
pacbio-tumor-only-hg008 | HG008   | make_examples        | 37m 40s      |          5
pacbio-tumor-only-hg008 | HG008   | call_variants        | 1h 26m 17s   |          5
pacbio-tumor-only-hg008 | HG008   | postprocess_variants | 2m 12s       |          5
pacbio-tumor-only-hg008 | HG008   | total                | 2h 6m 9s     |          5
ont-tumor-only-hg008    | HG008   | make_examples        | 30m 34s      |          5
ont-tumor-only-hg008    | HG008   | call_variants        | 1h 33m 40s   |          5
ont-tumor-only-hg008    | HG008   | postprocess_variants | 3m 5s        |          5
ont-tumor-only-hg008    | HG008   | total                | 2h 7m 20s    |          5
wgs-tumor-only          | HCC1395 | make_examples        | 24m 47s      |          5
wgs-tumor-only          | HCC1395 | call_variants        | 54m 53s      |          5
wgs-tumor-only          | HCC1395 | postprocess_variants | 1m 11s       |          5
wgs-tumor-only          | HCC1395 | total                | 1h 20m 52s   |          5
wes-tumor-only          | HCC1395 | make_examples        | 3m 30s       |          5
wes-tumor-only          | HCC1395 | call_variants        | 1m 10s       |          5
wes-tumor-only          | HCC1395 | postprocess_variants | 6s           |          5
wes-tumor-only          | HCC1395 | total                | 4m 47s       |          5
pacbio-tumor-only       | HCC1395 | make_examples        | 31m 30s      |          5
pacbio-tumor-only       | HCC1395 | call_variants        | 1h 24m 22s   |          5
pacbio-tumor-only       | HCC1395 | postprocess_variants | 2m 17s       |          5
pacbio-tumor-only       | HCC1395 | total                | 1h 58m 10s   |          5
ont-tumor-only          | HCC1395 | make_examples        | 23m 29s      |          5
ont-tumor-only          | HCC1395 | call_variants        | 1h 44m 12s   |          5
ont-tumor-only          | HCC1395 | postprocess_variants | 3m 12s       |          5
ont-tumor-only          | HCC1395 | total                | 2h 10m 54s   |          5
ffpe-wgs-tumor-only     | HCC1395 | make_examples        | 45m 9s       |          5
ffpe-wgs-tumor-only     | HCC1395 | call_variants        | 1h 5m 22s    |          5
ffpe-wgs-tumor-only     | HCC1395 | postprocess_variants | 1m 19s       |          5
ffpe-wgs-tumor-only     | HCC1395 | total                | 1h 51m 51s   |          5
ffpe-wes-tumor-only     | HCC1395 | make_examples        | 4m 12s       |          5
ffpe-wes-tumor-only     | HCC1395 | call_variants        | 1m 15s       |          5
ffpe-wes-tumor-only     | HCC1395 | postprocess_variants | 6s           |          5
ffpe-wes-tumor-only     | HCC1395 | total                | 5m 34s       |          5

<!-- mdformat: keep-sorted end -->

## How to reproduce the metrics on this page

For simplicity and consistency, we report runtime with a
[CPU instance with 96 CPUs](https://github.com/google/deepvariant/blob/r1.11/docs/deepvariant-details.md#command-for-a-cpu-only-machine-on-google-cloud-platform)
This is NOT the fastest or cheapest configuration.

Use `gcloud compute ssh` to log in to the newly created instance.

Download and run any of the following case study scripts:

```bash
# Get the script and its helper libraries.
BASE_URL=https://raw.githubusercontent.com/google/deepvariant/r1.11/scripts
curl -O "${BASE_URL}/inference_deepsomatic.sh"
curl -O "${BASE_URL}/inference_utils.sh"
curl -O "${BASE_URL}/docker_utils.sh"

# GIAB HG008 tumor-normal
bash inference_deepsomatic.sh --model_preset WGS_HG008
bash inference_deepsomatic.sh --model_preset PACBIO_HG008
bash inference_deepsomatic.sh --model_preset ONT_HG008

# GIAB HG008 tumor-only
bash inference_deepsomatic.sh --model_preset WGS_TUMOR_ONLY_HG008 --use_default_pon_filtering true --somatic_min_prob_ratio 0.2
bash inference_deepsomatic.sh --model_preset PACBIO_TUMOR_ONLY_HG008 --use_default_pon_filtering true --somatic_min_prob_ratio 0.2
bash inference_deepsomatic.sh --model_preset ONT_TUMOR_ONLY_HG008 --use_default_pon_filtering true --somatic_min_prob_ratio 0.2

# SEQC2 HCC1395 tumor-normal
bash inference_deepsomatic.sh --model_preset WGS
bash inference_deepsomatic.sh --model_preset WES
bash inference_deepsomatic.sh --model_preset PACBIO
bash inference_deepsomatic.sh --model_preset ONT
bash inference_deepsomatic.sh --model_preset FFPE_WGS
bash inference_deepsomatic.sh --model_preset FFPE_WES

# SEQC2 HCC1395 tumor-only
bash inference_deepsomatic.sh --model_preset WGS_TUMOR_ONLY --use_default_pon_filtering true --somatic_min_prob_ratio 0.2
bash inference_deepsomatic.sh --model_preset WES_TUMOR_ONLY --use_default_pon_filtering true
bash inference_deepsomatic.sh --model_preset PACBIO_TUMOR_ONLY --use_default_pon_filtering true --somatic_min_prob_ratio 0.2
bash inference_deepsomatic.sh --model_preset ONT_TUMOR_ONLY --use_default_pon_filtering true --somatic_min_prob_ratio 0.2
bash inference_deepsomatic.sh --model_preset FFPE_WGS_TUMOR_ONLY --use_default_pon_filtering true
bash inference_deepsomatic.sh --model_preset FFPE_WES_TUMOR_ONLY --use_default_pon_filtering true
```

Runtime metrics are taken from the resulting log after each stage of
DeepSomatic.

The accuracy metrics are computed using `prepare_somatic_aardvark` and
[Aardvark](https://github.com/PacificBiosciences/aardvark) (`aardvark compare`).
