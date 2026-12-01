# DeepSomatic ONT tumor-only case study

In this case study, we show an example of running DeepSomatic on ONT tumor-only
data. We use the Genome in a Bottle (GIAB) `HG008` tumor-normal cell line as an
example.

## Data details

`HG008` is a pancreatic ductal adenocarcinoma cell line with a matched normal
from the same donor, distributed by the GIAB consortium. We use the tumor reads
(Oxford Nanopore R10.4.1) and the reference genome published on the
[GIAB FTP site](https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/data_somatic/HG008/),
and evaluate against the NIST `HG008-T` somatic small variant draft benchmark
`v0.4`. We run the analysis on `chr1`, which is held out during training.

Please see the [metrics page](metrics.md) for details on runtime and data.

## Prepare environment

### Tools

[Docker](https://docs.docker.com/get-docker/) will be used to run DeepSomatic
and [Aardvark](https://github.com/PacificBiosciences/aardvark).
[samtools](http://www.htslib.org/) (built with HTTPS support) is used to
download only `chr1` of the reads and reference. On Ubuntu 22.04 `apt`
installs of `samtools`, set
`export HTS_PATH=/usr/lib/x86_64-linux-gnu/htslib` (or install `samtools`
via conda/bioconda) if HTTPS streaming fails with `Protocol not supported`.

### Download input data

We will be using the GRCh38 GIABv3 reference for this case study. The full
`HG008` BAM file is large (131 GB), so by default we stream only `chr1` from
the GIAB FTP site.

```bash
BASE="${HOME}/deepsomatic-ont-tumor-only-case-study"

# Set up input and output directory data
INPUT_DIR="${BASE}/input/data"
OUTPUT_DIR="${BASE}/output"

## Create local directory structure
mkdir -p "${INPUT_DIR}"
mkdir -p "${OUTPUT_DIR}"
mkdir -p "${OUTPUT_DIR}/aardvark_output"

GIAB_FTP=https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab
HG008_FTP=${GIAB_FTP}/data_somatic/HG008/Liss_lab

# samtools saves a copy of each remote index in the current
# directory, so run the downloads from a scratch directory.
mkdir -p "${BASE}/remote_index" && cd "${BASE}/remote_index"

# Download chr1 of the reference
samtools faidx ${GIAB_FTP}/release/references/GRCh38/GRCh38_GIABv3_no_alt_analysis_set_maskedGRC_decoys_MAP2K3_KMT2C_KCNJ18.fasta.gz \
  chr1 > ${INPUT_DIR}/GRCh38_GIABv3.chr1.fasta
samtools faidx ${INPUT_DIR}/GRCh38_GIABv3.chr1.fasta

# Download chr1 of the tumor bam file
samtools view -b -@ $(nproc) \
  ${HG008_FTP}/UCSC_ONT_20231003/HG008-T_GRCh38_GIABv3_ONT-R10.4.1-doradov0.3.4-5mCG-5hmC_63x_UCSC_20230905.bam \
  chr1 -o ${INPUT_DIR}/HG008-T_ont.chr1.bam
samtools index -@ $(nproc) ${INPUT_DIR}/HG008-T_ont.chr1.bam
cd "${BASE}" && rm -rf "${BASE}/remote_index"

# Download the truth VCF and benchmark regions BED
TRUTH_FTP=${HG008_FTP}/analysis/NIST_HG008-T_somatic-smvar_DraftBenchmark_V0.4-20261006/GRCh38
wget -P ${INPUT_DIR} "${TRUTH_FTP}"/HG008-T_somatic_smvar_benchmark_v0.4_GRCh38_all.bed
wget -P ${INPUT_DIR} "${TRUTH_FTP}"/HG008-T_somatic_smvar_benchmark_v0.4_GRCh38_tumorvariants.vcf.gz
wget -P ${INPUT_DIR} "${TRUTH_FTP}"/HG008-T_somatic_smvar_benchmark_v0.4_GRCh38_tumorvariants.vcf.gz.tbi
```

Alternatively, you can download the full BAM file instead of streaming `chr1`.
Replace the `samtools view` and `samtools index` pair above with a download of
the BAM and its index, and point `--reads_tumor` at the downloaded file. The
`--regions=chr1` flag below still restricts calling to `chr1`:

```bash
curl -o ${INPUT_DIR}/HG008-T_GRCh38_GIABv3_ONT-R10.4.1-doradov0.3.4-5mCG-5hmC_63x_UCSC_20230905.bam \
  ${HG008_FTP}/UCSC_ONT_20231003/HG008-T_GRCh38_GIABv3_ONT-R10.4.1-doradov0.3.4-5mCG-5hmC_63x_UCSC_20230905.bam
curl -o ${INPUT_DIR}/HG008-T_GRCh38_GIABv3_ONT-R10.4.1-doradov0.3.4-5mCG-5hmC_63x_UCSC_20230905.bam.bai \
  ${HG008_FTP}/UCSC_ONT_20231003/HG008-T_GRCh38_GIABv3_ONT-R10.4.1-doradov0.3.4-5mCG-5hmC_63x_UCSC_20230905.bam.bai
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
--model_type=ONT_TUMOR_ONLY \
--ref=${INPUT_DIR}/GRCh38_GIABv3.chr1.fasta \
--reads_tumor=${INPUT_DIR}/HG008-T_ont.chr1.bam \
--output_vcf=${OUTPUT_DIR}/HG008_deepsomatic_output.vcf.gz \
--sample_name_tumor="HG008_tumor" \
--num_shards=$(nproc) \
--logging_dir=${OUTPUT_DIR}/logs \
--intermediate_results_dir=${OUTPUT_DIR}/intermediate_results_dir \
--use_default_pon_filtering=true \
--somatic_min_prob_ratio=0.2 \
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

### Setting `--somatic_min_prob_ratio` for tumor purity

Without a matched normal, clonal somatic variants in a high-purity tumor have
allele fractions that look like germline variants, and by default many of them
are labeled `GERMLINE`. `--somatic_min_prob_ratio` rebalances that decision: a
site whose most likely class is germline is called somatic when
`P(somatic) / (P(germline) + P(somatic))` is at least this value. Leaving the
flag unset behaves like `0.5`, and values above `0.5` have no effect.

Estimated tumor purity | Suggested `--somatic_min_prob_ratio`
---------------------- | ------------------------------------
80% or higher          | `0.2`
Below 80%              | leave unset

`HG008-T` is a high-purity cell line, so this case study uses `0.2`. Lower
values recover more clonal somatic variants at the cost of more germline false
positives. Below 80% purity, setting this flag adds false positives and lowers
overall accuracy, so leave it unset unless purity is known to be high. This
guidance is based on cell-line dilution experiments, so treat it as a starting
point.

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
  --query_vcf=${OUTPUT_DIR}/HG008_deepsomatic_output.vcf.gz \
  --truth_vcf=${INPUT_DIR}/HG008-T_somatic_smvar_benchmark_v0.4_GRCh38_tumorvariants.vcf.gz \
  --truth_bed=${INPUT_DIR}/HG008-T_somatic_smvar_benchmark_v0.4_GRCh38_all.bed \
  --ref_fai=${INPUT_DIR}/GRCh38_GIABv3.chr1.fasta.fai \
  --regions=chr1 \
  --threads=$(nproc) \
  --output_dir=${OUTPUT_DIR}/aardvark_prepared

sudo docker run \
  -v ${INPUT_DIR}:${INPUT_DIR} \
  -v ${OUTPUT_DIR}:${OUTPUT_DIR} \
  quay.io/biocontainers/aardvark:"${AARDVARK_VERSION}" \
  aardvark compare \
  --reference ${INPUT_DIR}/GRCh38_GIABv3.chr1.fasta \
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

> Note: Tumor-only accuracy on `HG008` is lower than on `HCC1395`. The `HG008`
> benchmark includes many somatic indels in long homopolymers and tandem
> repeats. Also, without a matched normal, it is harder to tell somatic variants
> from germline variants. See the [metrics page](metrics.md) for whole-genome
> numbers.

You should see output similar to the following:

```
compare_label     comparison  region_label  filter  variant_type  truth_total  truth_tp  truth_fn  query_total  query_tp  query_fp  metric_recall        metric_precision     metric_f1            truth_fn_gt  query_fp_gt
deepsomatic.chr1  GT          ALL           ALL     ALL           1265         364       901       920          364       556       0.28774703557312253  0.39565217391304347  0.3331807780320366   0            0
deepsomatic.chr1  GT          ALL           ALL     Snv           686          333       353       699          333       366       0.48542274052478135  0.47639484978540775  0.4808664259927798   0            0
deepsomatic.chr1  GT          ALL           ALL     Insertion     362          12        350       101          12        89        0.03314917127071823  0.1188118811881188   0.05183585313174946  0            0
deepsomatic.chr1  GT          ALL           ALL     Deletion      217          19        198       120          19        101       0.08755760368663594  0.15833333333333333  0.11275964391691393  0            0
deepsomatic.chr1  GT          ALL           ALL     JointIndel    579          31        548       221          31        190       0.0535405872193437   0.14027149321266968  0.0775               0            0
```
