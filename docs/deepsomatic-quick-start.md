# DeepSomatic quick start

This is an explanation of how to use DeepSomatic.

## Background

To get started, you'll need the DeepSomatic programs (and some packages they
depend on), some test data, and of course a place to run them.

We've provided a Docker image, and some test data in a bucket on Google Cloud
Storage. The instructions below show how to download the data through the
corresponding public URLs from these data.

This setup requires a machine with the AVX instruction set. To see if your
machine meets this requirement, you can check the `/proc/cpuinfo` file, which
lists this information under "flags". If you do not have the necessary
instructions, see the next section for more information on how to build your own
Docker image.

### Use Docker to run DeepSomatic in one command.

## Get Docker image, models, and test data

### Get Docker image

```bash
BIN_VERSION="1.11.0"

sudo apt -y update
sudo apt-get -y install docker.io
sudo docker pull google/deepsomatic:"${BIN_VERSION}"
```

### Download test data

Before you start running, you need to have the following input files:

1.  A reference genome in [FASTA] format and its corresponding index file
    (.fai).

1.  An aligned reads file in [BAM] format and its corresponding index file
    (.bai). You get this by aligning the reads from a sequencing instrument,
    using an aligner like [BWA] for example.

We've prepared a small test data bundle for use in this quick start guide that
can be downloaded to your instance from the public URLs.

Download the test bundle:

```bash
INPUT_DIR="${PWD}/deepsomatic-quickstart-testdata"
DATA_HTTP_DIR="https://storage.googleapis.com/deepvariant/deepsomatic-case-studies/quick-start"

mkdir -p ${INPUT_DIR}
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/S1395_WGS_ilm_normal.bwa.dedup.chr1.quickstart.bam
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/S1395_WGS_ilm_normal.bwa.dedup.chr1.quickstart.bam.bai
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/S1395_WGS_ilm_tumor.bwa.dedup.chr1.quickstart.bam
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/S1395_WGS_ilm_tumor.bwa.dedup.chr1.quickstart.bam.bai
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/GRCh38_no_alts_chr1.fasta
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/GRCh38_no_alts_chr1.fasta.fai
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/SEQC2_truth.chr1.quick_start.vcf.gz
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/SEQC2_truth.chr1.quick_start.vcf.gz.tbi
wget -P ${INPUT_DIR} "${DATA_HTTP_DIR}"/SEQC2_truth.chr1.quick_start.curated_hp14_tr15_slop3.bed
```

This should create a subdirectory in the current directory containing the actual
data files:

```bash
ls -1 ${INPUT_DIR}
```

outputting:

```
GRCh38_no_alts_chr1.fasta
GRCh38_no_alts_chr1.fasta.fai
S1395_WGS_ilm_normal.bwa.dedup.chr1.quickstart.bam
S1395_WGS_ilm_normal.bwa.dedup.chr1.quickstart.bam.bai
S1395_WGS_ilm_tumor.bwa.dedup.chr1.quickstart.bam
S1395_WGS_ilm_tumor.bwa.dedup.chr1.quickstart.bam.bai
SEQC2_truth.chr1.quick_start.curated_hp14_tr15_slop3.bed
SEQC2_truth.chr1.quick_start.vcf.gz
SEQC2_truth.chr1.quick_start.vcf.gz.tbi
```

## Run DeepSomatic with one command

DeepSomatic consists of 3 main binaries: `make_examples_somatic`,
`call_variants`, and `postprocess_variants`. To make it easier to run, we create
one entrypoint that can be directly run as a docker command.

```bash
OUTPUT_DIR="${PWD}/quickstart-output"
mkdir -p "${OUTPUT_DIR}"
```

You can run everything with the following command:

```bash
sudo docker run \
-v ${INPUT_DIR}:${INPUT_DIR} \
-v ${OUTPUT_DIR}:${OUTPUT_DIR} \
google/deepsomatic:"${BIN_VERSION}" \
run_deepsomatic \
--model_type=WGS \
--ref=${INPUT_DIR}/GRCh38_no_alts_chr1.fasta \
--reads_normal=${INPUT_DIR}/S1395_WGS_ilm_normal.bwa.dedup.chr1.quickstart.bam \
--reads_tumor=${INPUT_DIR}/S1395_WGS_ilm_tumor.bwa.dedup.chr1.quickstart.bam \
--output_vcf=${OUTPUT_DIR}/HCC1395_deepsomatic_quickstart.vcf.gz \
--output_gvcf=${OUTPUT_DIR}/HCC1395_deepsomatic_quickstart.g.vcf.gz \
--sample_name_tumor="tumor" \
--sample_name_normal="normal" \
--num_shards=1 \
--logging_dir=${OUTPUT_DIR}/logs \
--vcf_stats_report=true \
--intermediate_results_dir ${OUTPUT_DIR}/intermediate_results_dir \
--regions=chr1:10,000,000-10,100,000
```

NOTE: If you want to look at all the commands being run, you can add
`--dry_run=true` to the command above, which will print out all the commands
but not execute them.

This will generate 5 files and 2 directories in `${OUTPUT_DIR}`:

```bash
ls -1 ${OUTPUT_DIR}
```

outputting:

```
HCC1395_deepsomatic_quickstart.g.vcf.gz
HCC1395_deepsomatic_quickstart.g.vcf.gz.tbi
HCC1395_deepsomatic_quickstart.vcf.gz
HCC1395_deepsomatic_quickstart.vcf.gz.tbi
HCC1395_deepsomatic_quickstart.visual_report.html
intermediate_results_dir
logs
```

The directory "intermediate_results_dir" exists because
`--intermediate_results_dir` is specified. This directory contains the
intermediate output of make_examples_somatic and call_variants steps.

## Notes on GPU image

If you are using GPUs, you can pull the GPU version, and make sure you run with
`--gpus 1`. `call_variants` is the only step that uses the GPU, and can only use
one at a time. `make_examples_somatic` and `postprocess_variants` do not run on
GPU.

```bash
sudo docker run --gpus 1 \
-v ${INPUT_DIR}:${INPUT_DIR} \
-v ${OUTPUT_DIR}:${OUTPUT_DIR} \
google/deepsomatic:"${BIN_VERSION}-gpu" \
run_deepsomatic \
...
```

## Notes on Singularity

The commands below work with both Singularity and Apptainer (substitute
`apptainer` for `singularity` if your cluster uses Apptainer). Bind-mount
`${INPUT_DIR}` and `${OUTPUT_DIR}` with `-B` whenever your data is outside
`$HOME`.

### CPU version

```bash
# Pull the image (creates deepsomatic_${BIN_VERSION}.sif).
singularity pull docker://google/deepsomatic:"${BIN_VERSION}"

# Run DeepSomatic (increase --num_shards to the number of CPU cores available).
singularity run \
  -B /usr/lib/locale/:/usr/lib/locale/,"${INPUT_DIR}":"${INPUT_DIR}","${OUTPUT_DIR}":"${OUTPUT_DIR}" \
  deepsomatic_"${BIN_VERSION}".sif \
  run_deepsomatic \
  --model_type=WGS \
  --ref="${INPUT_DIR}/GRCh38_no_alts_chr1.fasta" \
  --reads_normal="${INPUT_DIR}/S1395_WGS_ilm_normal.bwa.dedup.chr1.quickstart.bam" \
  --reads_tumor="${INPUT_DIR}/S1395_WGS_ilm_tumor.bwa.dedup.chr1.quickstart.bam" \
  --output_vcf="${OUTPUT_DIR}/HCC1395_deepsomatic_quickstart.vcf.gz" \
  --output_gvcf="${OUTPUT_DIR}/HCC1395_deepsomatic_quickstart.g.vcf.gz" \
  --sample_name_tumor="tumor" \
  --sample_name_normal="normal" \
  --num_shards=1 \
  --logging_dir="${OUTPUT_DIR}/logs" \
  --vcf_stats_report=true \
  --intermediate_results_dir="${OUTPUT_DIR}/intermediate_results_dir" \
  --regions=chr1:10,000,000-10,100,000
```

### GPU version

```bash
# Pull the GPU image (creates deepsomatic_${BIN_VERSION}-gpu.sif).
singularity pull docker://google/deepsomatic:"${BIN_VERSION}-gpu"

# Run DeepSomatic on a GPU (both "--nv" and the "-gpu" image are required).
singularity run --nv \
  -B /usr/lib/locale/:/usr/lib/locale/,"${INPUT_DIR}":"${INPUT_DIR}","${OUTPUT_DIR}":"${OUTPUT_DIR}" \
  deepsomatic_"${BIN_VERSION}"-gpu.sif \
  run_deepsomatic \
  ...
```

### Addressing compatibility issues

By default, Singularity forwards all host environment variables into the
container, which can cause conflicts with Python or conda environments installed
on the host. Pass `--cleanenv` to run with a minimal container environment:

```bash
singularity run --cleanenv \
  -B /usr/lib/locale/:/usr/lib/locale/,"${INPUT_DIR}":"${INPUT_DIR}","${OUTPUT_DIR}":"${OUTPUT_DIR}" \
  deepsomatic_"${BIN_VERSION}".sif \
  run_deepsomatic \
  ...
```

## Evaluating the results

Here we use `prepare_somatic_aardvark` (bundled in the DeepSomatic container)
and [Aardvark](https://github.com/PacificBiosciences/aardvark) to evaluate the
resulting 100 kilobase VCF file (`chr1:10,000,000-10,100,000`). This serves as a
quick check to ensure the three DeepSomatic commands ran correctly.

> **Note:** This quick start uses a repeat-curated SEQC2 confident regions BED
> (`SEQC2_truth.chr1.quick_start.curated_hp14_tr15_slop3.bed`) that masks
> homopolymers >=14 bp and tandem repeats >=15 bp. See the
> [metrics page](metrics.md#evaluation-methodology) for details.

```bash
AARDVARK_VERSION="0.10.5--h4349ce8_0"
sudo docker pull quay.io/biocontainers/aardvark:"${AARDVARK_VERSION}"

sudo docker run \
  -v ${INPUT_DIR}:${INPUT_DIR} \
  -v ${OUTPUT_DIR}:${OUTPUT_DIR} \
  google/deepsomatic:"${BIN_VERSION}" \
  prepare_somatic_aardvark \
  --query_vcf=${OUTPUT_DIR}/HCC1395_deepsomatic_quickstart.vcf.gz \
  --truth_vcf=${INPUT_DIR}/SEQC2_truth.chr1.quick_start.vcf.gz \
  --truth_bed=${INPUT_DIR}/SEQC2_truth.chr1.quick_start.curated_hp14_tr15_slop3.bed \
  --ref_fai=${INPUT_DIR}/GRCh38_no_alts_chr1.fasta.fai \
  --regions=chr1:10,000,000-10,100,000 \
  --threads=1 \
  --output_dir=${OUTPUT_DIR}/aardvark_prepared

sudo docker run \
  -v ${INPUT_DIR}:${INPUT_DIR} \
  -v ${OUTPUT_DIR}:${OUTPUT_DIR} \
  quay.io/biocontainers/aardvark:"${AARDVARK_VERSION}" \
  aardvark compare \
  --reference ${INPUT_DIR}/GRCh38_no_alts_chr1.fasta \
  --truth-vcf ${OUTPUT_DIR}/aardvark_prepared/truth.prepared.vcf.gz \
  --query-vcf ${OUTPUT_DIR}/aardvark_prepared/query.prepared.vcf.gz \
  --regions ${OUTPUT_DIR}/aardvark_prepared/eval_regions.bed \
  --compare-label deepsomatic.quickstart \
  --threads 1 \
  --output-dir ${OUTPUT_DIR}/aardvark_output

awk -F'\t' 'NR==1 || ($2=="GT" && $3=="ALL" && ($4=="PASS" || $4=="ALL"))' ${OUTPUT_DIR}/aardvark_output/summary.tsv | column -t -s $'\t'
```

You should see output similar to the following:

```
compare_label           comparison  region_label  filter  variant_type  truth_total  truth_tp  truth_fn  query_total  query_tp  query_fp  metric_recall  metric_precision  metric_f1  truth_fn_gt  query_fp_gt
deepsomatic.quickstart  GT          ALL           ALL     ALL           1            1         0         1            1         0         1.0            1.0               1.0        0            0
deepsomatic.quickstart  GT          ALL           ALL     Snv           1            1         0         1            1         0         1.0            1.0               1.0        0            0
```
