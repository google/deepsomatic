# DeepSomatic FFPE WGS tumor-only case study

In this case study, we show an example of running DeepSomatic on FFPE WGS
tumor-only data. We use HCC1395 as an example for this case study.

## Data details

For this case study, we use HCC1395 as an example. We run the analysis on `chr1`
that we hold out during training.

Please see the [metrics page](metrics.md) for details on runtime and data.

> **Note:** This case study uses a repeat-curated SEQC2 confident regions BED
> (`High-Confidence_Regions_v1.2.curated_hp14_tr15_slop3.bed`) that masks
> homopolymers >=14 bp and tandem repeats >=15 bp. See the
> [metrics page](metrics.md#evaluation-methodology) for details.

## Allele frequency channel

For accurate tumor-only calling, this FFPE WGS model uses the allele-frequency
channel with 1000 Genomes population allele frequencies (`AF >= 0.05`) to help
distinguish germline variants from somatic variants during inference. By
default, this VCF is configured for the GRCh38 reference; pass
`--make_examples_extra_args="population_vcfs=..."` to customize it.

## Prepare environment

### Tools

[Docker](https://docs.docker.com/get-docker/) will be used to run DeepSomatic
and [Aardvark](https://github.com/PacificBiosciences/aardvark).

### Download input data

We will be using GRCh38 for this case study.

```bash
BASE="${HOME}/deepsomatic-ffpe-wgs-tumor-only-case-study"

# Set up input and output directory data
INPUT_DIR="${BASE}/input/data"
OUTPUT_DIR="${BASE}/output"

## Create local directory structure
mkdir -p "${INPUT_DIR}"
mkdir -p "${OUTPUT_DIR}"
mkdir -p "${OUTPUT_DIR}/aardvark_output"

# Download bam files to input directory
HTTPDIR=https://storage.googleapis.com/deepvariant/deepsomatic-case-studies/deepsomatic-chr1-case-studies
# Download the reference files
curl ${HTTPDIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna > ${INPUT_DIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna
curl ${HTTPDIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna.fai > ${INPUT_DIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna.fai

# Download the bam file
curl ${HTTPDIR}/HCC1395_ffpe_wgs.tumor.chr1.bam > ${INPUT_DIR}/HCC1395_ffpe_wgs.tumor.chr1.bam
curl ${HTTPDIR}/HCC1395_ffpe_wgs.tumor.chr1.bam.bai > ${INPUT_DIR}/HCC1395_ffpe_wgs.tumor.chr1.bam.bai

# Download truth VCF and curated confident regions BED
DATA_HTTP_DIR=https://storage.googleapis.com/deepvariant/deepsomatic-case-studies/SEQC2-S1395-truth
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/High-Confidence_Regions_v1.2.curated_hp14_tr15_slop3.bed
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/high-confidence_sINDEL_sSNV_in_HC_regions_v1.2.1.merged.vcf.gz
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/high-confidence_sINDEL_sSNV_in_HC_regions_v1.2.1.merged.vcf.gz.tbi
```

## Running DeepSomatic with one command

The DeepSomatic pipeline consists of 3 steps: `make_examples_somatic`,
`call_variants`, and `postprocess_variants`. You can run DeepSomatic with one
command using the `run_deepsomatic` script.

### Running on a CPU-only machine

```bash
BIN_VERSION="1.11.0"

sudo docker pull google/deepsomatic:"${BIN_VERSION}"

sudo docker run \
-v ${INPUT_DIR}:${INPUT_DIR} \
-v ${OUTPUT_DIR}:${OUTPUT_DIR} \
google/deepsomatic:"${BIN_VERSION}" \
run_deepsomatic \
--model_type=FFPE_WGS_TUMOR_ONLY \
--ref=${INPUT_DIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna \
--reads_tumor=${INPUT_DIR}/HCC1395_ffpe_wgs.tumor.chr1.bam \
--output_vcf=${OUTPUT_DIR}/HCC1395_deepsomatic_output.vcf.gz \
--sample_name_tumor="HCC1395Tumor" \
--num_shards=$(nproc) \
--logging_dir=${OUTPUT_DIR}/logs \
--intermediate_results_dir=${OUTPUT_DIR}/intermediate_results_dir \
--use_default_pon_filtering=true \
--regions=chr1
```

By using `--use_default_pon_filtering=true`, candidate somatic calls are
filtered against the bundled GRCh38 Panel of Normals (PoN) VCF
(`PON_gnomad_1000g_CoLoRSdb.GRCh38.vcf.gz`), built from gnomAD v4.1 Genomes,
CoLoRSdb v1.1.0, and the 1000 Genomes Project v3 NYGC 30x callset. Known
somatic, oncogenic, and pathogenic alleles from NCBI ClinVar are excluded from
the PoN so recurrent cancer hotspots are not masked; see the
[dataset attributions](https://github.com/google/deepsomatic/blob/r1.11/README.md#panel-of-normals-dataset-attributions)
in the README. This PoN is for research use only and is not intended for direct
diagnostic use or medical decision-making.

By default, population alleles with `INFO/AF >= 0.0001` (`1e-4`) are filtered;
pass `--pon_min_af=1e-5` to filter rarer germline SNVs down to `1e-5`,
`--pon_min_af=1e-3` for a `0.001` threshold, or
`--use_default_pon_filtering=false` if you run custom post-filtering.

NOTE: If you want to run each of the steps separately, add `--dry_run=true` to
the command above to figure out what flags you need in each step. Based on the
different model types, different flags are needed in the `make_examples_somatic`
step.

`--intermediate_results_dir` flag is optional. By specifying it, the
intermediate outputs of `make_examples_somatic` and `call_variants` stages can
be found in the directory.

## Evaluating the results with Aardvark

Prepare the somatic query and truth VCFs and evaluation regions using
`prepare_somatic_aardvark`, then run `aardvark compare`:

```bash
AARDVARK_VERSION="0.10.5--h4349ce8_0"
sudo docker pull quay.io/biocontainers/aardvark:"${AARDVARK_VERSION}"

sudo docker run \
  -v ${INPUT_DIR}:${INPUT_DIR} \
  -v ${OUTPUT_DIR}:${OUTPUT_DIR} \
  google/deepsomatic:"${BIN_VERSION}" \
  prepare_somatic_aardvark \
  --query_vcf=${OUTPUT_DIR}/HCC1395_deepsomatic_output.vcf.gz \
  --truth_vcf=${INPUT_DIR}/high-confidence_sINDEL_sSNV_in_HC_regions_v1.2.1.merged.vcf.gz \
  --truth_bed=${INPUT_DIR}/High-Confidence_Regions_v1.2.curated_hp14_tr15_slop3.bed \
  --ref_fai=${INPUT_DIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna.fai \
  --regions=chr1 \
  --threads=$(nproc) \
  --output_dir=${OUTPUT_DIR}/aardvark_prepared

sudo docker run \
  -v ${INPUT_DIR}:${INPUT_DIR} \
  -v ${OUTPUT_DIR}:${OUTPUT_DIR} \
  quay.io/biocontainers/aardvark:"${AARDVARK_VERSION}" \
  aardvark compare \
  --reference ${INPUT_DIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna \
  --truth-vcf ${OUTPUT_DIR}/aardvark_prepared/truth.prepared.vcf.gz \
  --query-vcf ${OUTPUT_DIR}/aardvark_prepared/query.prepared.vcf.gz \
  --regions ${OUTPUT_DIR}/aardvark_prepared/eval_regions.bed \
  --compare-label deepsomatic.chr1 \
  --threads $(nproc) \
  --output-dir ${OUTPUT_DIR}/aardvark_output
```

Event-level genotype (`GT`) precision, recall, and F1 across `Snv`, `Insertion`,
`Deletion`, and `JointIndel` (`ALL` regions) are written to
`${OUTPUT_DIR}/aardvark_output/summary.tsv`. `prepare_somatic_aardvark` keeps
only `PASS` query calls, so the `filter=ALL` rows reflect `PASS` calls:

```bash
awk -F'\t' 'NR==1 || ($2=="GT" && $3=="ALL" && ($4=="PASS" || $4=="ALL"))' ${OUTPUT_DIR}/aardvark_output/summary.tsv | column -t -s $'\t'
```

You should see output similar to the following:

```
compare_label     comparison  region_label  filter  variant_type  truth_total  truth_tp  truth_fn  query_total  query_tp  query_fp  metric_recall        metric_precision    metric_f1            truth_fn_gt  query_fp_gt
deepsomatic.chr1  GT          ALL           ALL     ALL           3506         1988      1518      2492         1988      504       0.5670279520821448   0.797752808988764   0.6628876292097365   0            0
deepsomatic.chr1  GT          ALL           ALL     Snv           3389         1938      1451      2420         1938      482       0.5718501032753025   0.8008264462809918  0.6672404888965399   0            0
deepsomatic.chr1  GT          ALL           ALL     Insertion     8            2         6         6            2         4         0.25                 0.3333333333333333  0.28571428571428575  0            0
deepsomatic.chr1  GT          ALL           ALL     Deletion      109          48        61        66           48        18        0.44036697247706424  0.7272727272727273  0.5485714285714286   0            0
deepsomatic.chr1  GT          ALL           ALL     JointIndel    117          50        67        72           50        22        0.42735042735042733  0.6944444444444444  0.5291005291005291   0            0
```
