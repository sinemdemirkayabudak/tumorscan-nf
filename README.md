# TumorScan-NF

A production-grade, fully automated Nextflow pipeline for somatic variant calling from paired tumor-normal Whole Exome Sequencing (WES) data. Built to mimic real-world pharma bioinformatics workflows.

## Project Overview

**TumorScan-NF** processes paired tumor-normal WES samples through quality control, alignment, somatic mutation detection, clinical annotation, and ML-based prioritization—delivering an interpretable HTML report with actionable variant insights. The pipeline is built with **Nextflow DSL2**, enabling scalable, reproducible execution across diverse computing environments (HPC, cloud, local).

---

## Pipeline Architecture

### Processing Stages

| Stage | Tool | Input | Output |
|-------|------|-------|--------|
| **Quality Control** | FastQC + MultiQC | FASTQ | QC reports |
| **Read Trimming** | Trim Galore / Fastp | FASTQ | trimmed FASTQ |
| **Alignment** | BWA-MEM2 | FASTQ | SAM → BAM |
| **Post-alignment** | GATK MarkDuplicates, BQSR | BAM | processed BAM |
| **Somatic Calling** | GATK Mutect2 (tumor-normal) | BAM | VCF |
| **Filtering** | GATK FilterMutectCalls | VCF | filtered VCF |
| **Annotation** | ANNOVAR / VEP | VCF | annotated TSV |
| **Signature Analysis** | SigProfilerExtractor | VCF | mutational signatures |
| **ML Prioritization** | scikit-learn classifier | TSV | ranked variants |
| **Reporting** | MultiQC + custom Python/R | All | HTML report |

---

## References

- [Nextflow Documentation](https://www.nextflow.io/)
- [GATK Best Practices for Somatic Analysis](https://gatk.broadinstitute.org/)
- [VEP Variant Annotation](https://www.ensembl.org/vep)