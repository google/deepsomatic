# DeepSomatic FFPE WGS case study

In this case study, we show an example of running DeepSomatic on FFPE WGS data.
We use HCC1395 as an example for this case study.

## Data details

For this case study, we use HCC1395 as an example. We run the analysis on `chr1`
that we hold out during training.

Please see the [metrics page](metrics.md) for details on runtime and data.

> **Note:** This case study uses a repeat-curated SEQC2 confident regions BED
> (`High-Confidence_Regions_v1.2.curated_hp14_tr15_slop3.bed`) that masks
> homopolymers >=14 bp and tandem repeats >=15 bp. See the
> [metrics page](metrics.md#evaluation-methodology) for details.

## Prepare environment

### Tools

[Docker](https://docs.docker.com/get-docker/) will be used to run DeepSomatic
and [Aardvark](https://github.com/PacificBiosciences/aardvark).

### Download input data

We will be using GRCh38 for this case study.

```bash
BASE="${HOME}/deepsomatic-ffpe-wgs-case-study"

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

# Download the bam files
curl ${HTTPDIR}/HCC1395_ffpe_wgs.normal.chr1.bam > ${INPUT_DIR}/HCC1395_ffpe_wgs.normal.chr1.bam
curl ${HTTPDIR}/HCC1395_ffpe_wgs.normal.chr1.bam.bai > ${INPUT_DIR}/HCC1395_ffpe_wgs.normal.chr1.bam.bai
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
--model_type=FFPE_WGS \
--ref=${INPUT_DIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna \
--reads_normal=${INPUT_DIR}/HCC1395_ffpe_wgs.normal.chr1.bam \
--reads_tumor=${INPUT_DIR}/HCC1395_ffpe_wgs.tumor.chr1.bam \
--output_vcf=${OUTPUT_DIR}/HCC1395_deepsomatic_output.vcf.gz \
--sample_name_tumor="HCC1395Tumor" \
--sample_name_normal="HCC1395Normal" \
--num_shards=$(nproc) \
--logging_dir=${OUTPUT_DIR}/logs \
--intermediate_results_dir=${OUTPUT_DIR}/intermediate_results_dir \
--regions=chr1
```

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
compare_label     comparison  region_label  filter  variant_type  truth_total  truth_tp  truth_fn  query_total  query_tp  query_fp  metric_recall       metric_precision    metric_f1           truth_fn_gt  query_fp_gt
deepsomatic.chr1  GT          ALL           ALL     ALL           3506         2903      603       3091         2903      188       0.8280091272104962  0.939178259462957   0.8800970137941488  0            0
deepsomatic.chr1  GT          ALL           ALL     Snv           3389         2807      582       2976         2807      169       0.8282679256417822  0.9432123655913979  0.8820109976433621  0            0
deepsomatic.chr1  GT          ALL           ALL     Insertion     8            5         3         9            5         4         0.625               0.5555555555555556  0.5882352941176471  0            0
deepsomatic.chr1  GT          ALL           ALL     Deletion      109          91        18        106          91        15        0.8348623853211009  0.8584905660377359  0.8465116279069768  0            0
deepsomatic.chr1  GT          ALL           ALL     JointIndel    117          96        21        115          96        19        0.8205128205128205  0.8347826086956521  0.8275862068965518  0            0
```
