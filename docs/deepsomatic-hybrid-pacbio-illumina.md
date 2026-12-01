# DeepSomatic Hybrid (PacBio Tumor and Illumina Normal) Model case study

In this case study, we show an example of running DeepSomatic using a custom
hybrid model that uses PacBio for tumor data and Illumina for a normal sample.

This experimental model was originally shared as part of the r1.9 documentation.
Inclusion of updated version of this model in future releases is not guaranteed.

We use HCC1395 as an example for this case study.

## Data details

For this case study, we use HCC1395 as an example and run the analysis on chr1,
which we hold out from training.

> **Note:** This case study uses a repeat-curated SEQC2 confident regions BED
> (`High-Confidence_Regions_v1.2.curated_hp14_tr15_slop3.bed`) that masks
> homopolymers >=14 bp and tandem repeats >=15 bp. See the
> [metrics page](metrics.md#evaluation-methodology) for details.

## Prepare environment

### Tools

[Docker](https://docs.docker.com/get-docker/) will be used to run DeepSomatic
and [Aardvark](https://github.com/PacificBiosciences/aardvark) will be used to
analyze the results.

You will also need `gcloud storage` to download datasets.

### Download input data

We will be using GRCh38 for this case study.

```bash
BASE="${HOME}/deepsomatic-hybrid-pb_t-illumina_n-case-study"

# Set up input and output directory data
INPUT_DIR="${BASE}/input/data"
OUTPUT_DIR="${BASE}/output"

## Create local directory structure
mkdir -p "${INPUT_DIR}"
mkdir -p "${OUTPUT_DIR}"
mkdir -p "${OUTPUT_DIR}/aardvark_output"

# Download PacBio Tumor Bam
gcloud storage cp gs://deepvariant/deepsomatic-case-studies/deepsomatic-chr1-case-studies/HCC1395.GRCh38.tumor.chr1.nygc.bam* ${INPUT_DIR}/

# Download Illumina Normal WGS
gcloud storage cp gs://deepvariant/deepsomatic-case-studies/deepsomatic-chr1-case-studies/HCC1395_wgs.normal.chr1.bam* ${INPUT_DIR}/

# Download a reference genome
gcloud storage cp gs://deepvariant/deepsomatic-case-studies/deepsomatic-chr1-case-studies/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna* ${INPUT_DIR}/

# Download truth VCF and curated confident regions BED
gcloud storage cp gs://deepvariant/deepsomatic-case-studies/SEQC2-S1395-truth/High-Confidence_Regions_v1.2.curated_hp14_tr15_slop3.bed \
gs://deepvariant/deepsomatic-case-studies/SEQC2-S1395-truth/high-confidence_sINDEL_sSNV_in_HC_regions_v1.2.1.merged.vcf.gz* \
${INPUT_DIR}/

# Download the model
gcloud storage cp gs://deepvariant/models/experimental/deepsomatic_hybrid/exp_157994267/* ${INPUT_DIR}
```

## Running DeepSomatic with one command

DeepSomatic pipeline consists of 3 steps: `make_examples_somatic`,
`call_variants`, and `postprocess_variants`. You can run DeepSomatic with one
command using the `run_deepsomatic` script.

### Running on a CPU-only machine

Run DeepSomatic with the hybrid model:

```bash
# Make sure these are set:
BASE="${HOME}/deepsomatic-hybrid-pb_t-illumina_n-case-study"
INPUT_DIR="${BASE}/input/data"
OUTPUT_DIR="${BASE}/output"

# Set DeepSomatic version:
BIN_VERSION="1.11.0"

sudo docker pull google/deepsomatic:"${BIN_VERSION}"
sudo docker run \
  -v ${INPUT_DIR}:${INPUT_DIR} \
  -v ${OUTPUT_DIR}:${OUTPUT_DIR} \
  google/deepsomatic:"${BIN_VERSION}" \
  run_deepsomatic \
    --model_type=PACBIO \
    --ref=${INPUT_DIR}/GCA_000001405.15_GRCh38_no_alt_analysis_set.chr1.fna \
    --reads_tumor=${INPUT_DIR}/HCC1395.GRCh38.tumor.chr1.nygc.bam \
    --reads_normal=${INPUT_DIR}/HCC1395_wgs.normal.chr1.bam \
    --output_vcf=${OUTPUT_DIR}/HCC1395_ds_hybrid_output.vcf.gz \
    --sample_name_tumor="HCC1395Tumor" \
    --num_shards=$(nproc) \
    --logging_dir=${OUTPUT_DIR}/logs \
    --make_examples_extra_args="vsc_min_fraction_snps=0.02,vsc_min_count_snps=1,parse_sam_aux_fields=true,sort_by_haplotypes=true,phase_reads=true,realign_reads=true,alt_aligned_pileup=diff_channels,min_mapping_quality=5,track_ref_reads=true,partition_size=25000,vsc_max_fraction_snps_for_non_target_sample=0.5,vsc_min_fraction_indels=0.1,vsc_max_fraction_indels_for_non_target_sample=0.5,channel_list='BASE_CHANNELS,haplotype,insert_size',max_reads_per_partition=0,max_reads_for_dynamic_bases_per_region=3000,pileup_image_width=221" \
    --intermediate_results_dir=${OUTPUT_DIR}/intermediate_results_dir \
    --customized_model=${INPUT_DIR}/checkpoint-265728-0.94768-1 \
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
    --query_vcf=${OUTPUT_DIR}/HCC1395_ds_hybrid_output.vcf.gz \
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

awk -F'\t' 'NR==1 || ($2=="GT" && $3=="ALL" && ($4=="PASS" || $4=="ALL"))' ${OUTPUT_DIR}/aardvark_output/summary.tsv | column -t -s $'\t'
```

You should see output similar to the following:

```
compare_label     comparison  region_label  filter  variant_type  truth_total  truth_tp  truth_fn  query_total  query_tp  query_fp  metric_recall       metric_precision    metric_f1           truth_fn_gt  query_fp_gt
deepsomatic.chr1  GT          ALL           ALL     ALL           3506         3310      196       3490         3310      180       0.944095835710211   0.9484240687679083  0.9462550028587765  0            0
deepsomatic.chr1  GT          ALL           ALL     Snv           3389         3217      172       3390         3217      173       0.9492475656535851  0.9489675516224189  0.9491075379849535  0            0
deepsomatic.chr1  GT          ALL           ALL     Insertion     8            4         4         4            4         0         0.5                 1.0                 0.6666666666666666  0            0
deepsomatic.chr1  GT          ALL           ALL     Deletion      109          89        20        96           89        7         0.8165137614678899  0.9270833333333334  0.8682926829268294  0            0
deepsomatic.chr1  GT          ALL           ALL     JointIndel    117          93        24        100          93        7         0.7948717948717948  0.93                0.8571428571428572  0            0
```

If you have any questions or feedback about this model, you can let us know by
opening an issue on GitHub at https://github.com/google/deepsomatic/issues.
