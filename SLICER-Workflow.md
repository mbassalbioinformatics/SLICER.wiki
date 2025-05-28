# SLICER Workflow

This page describes the step-by-step computational workflow SLICER employs to process your PacBio long-read sequencing data.

![SLICER Workflow](https://private-user-images.githubusercontent.com/42388216/448502920-38f68a1b-648b-435d-9cc3-8e2a42228c2b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg0Njg4NjQsIm5iZiI6MTc0ODQ2ODU2NCwicGF0aCI6Ii80MjM4ODIxNi80NDg1MDI5MjAtMzhmNjhhMWItNjQ4Yi00MzVkLTljYzMtOGUyYTQyMjI4YzJiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA1MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNTI4VDIxNDI0NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTA0MWY1N2Q3Y2Q0NTY2NDAwOWFkYzgyNGM1NDIxYjcwZDQ3NDg1ZmI1NjU4NzQ2YzcyOGNmM2YwNjg2YzU0MGImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.dTRDDwjPFPPqgGBzmqt9fxUJWFTdDuLih63UBCBLesY)

## Stage 1: Input Processing and Initial Filtering

1.  **Loading Data:** SLICER begins by reading the input PacBio/ONT sequencing file (`.ubam` or `.fq.gz`).
2.  **Anchor Sequence Identification:** For each read, SLICER searches for the four critical anchor sequences:
    * `LFS_end` (last `slen` bases of `lfs_sequence`)
    * `RFS_start` (first `slen` bases of `rfs_sequence`)
    * `RFS_end` (last `slen` bases of `rfs_sequence`)
    * `RBS_start` (first `slen` bases of `rbs_sequence`)
    
These searches require an **exact match** to the defined anchor motifs.

3.  **Initial Read Discard:**
    * If **any** of these four anchor sequences are not found in a read, that read is immediately discarded. This step assumes that missing anchors indicate a failed assembly or an irrelevant DNA fragment.
    * Statistics on which anchors were missing in discarded reads are compiled and can be visualized in a Venn diagram in the output reports.

## Stage 2: Region of Interest (ROI) Extraction and Trimming

1.  **Defining the ROI:** For reads that pass the initial filtering (all four anchors found), SLICER defines the Region of Interest (ROI) as the sequence spanning from the start of `LFS_end` to the end of `RBS_start`. Conceptually, this is:
    `LFS_end + Barcode + RFS_start + ... + RFS_end + Core Sequence + RBS_start`
    More precisely, SLICER extracts:
    * The **Barcode** sequence: located between `LFS_end` and `RFS_start`.
    * The **Core Sequence**: located between `RFS_end` and `RBS_start`.
    * The full **RFS (Right Flanking Sequence)**: located between `RFS_start` and `RFS_end`.
2.  **Trimming:** SLICER effectively "trims" the read by focusing subsequent analyses only on these extracted Barcode and Core sequences, along with their defining anchors. This significantly reduces data size and processing time for downstream steps. The extracted ROI for each read is: `LFS_end_sequence + Barcode + RFS_sequence + Core_sequence`.

## Stage 3: Barcode Length Filtering

1.  **Barcode Length Calculation:** After extracting barcodes, SLICER analyzes their lengths.
2.  **Mode Determination:** It calculates the statistical mode of barcode lengths from an initial sample of reads (e.g., the first 1000 processed reads). This mode is assumed to be the expected length of valid barcodes.
3.  **Acceptable Length Range:** An acceptable barcode length range is determined based on this mode. By default, this might be `[mode * 0.75, mode * 1.5]`. Users can adjust these factors via `min_barcode_len_factor` and `max_barcode_len_factor` in the configuration.
4.  **Filtering by Barcode Length:** Reads with extracted barcode lengths falling outside this acceptable range are discarded.
5.  **Reporting:** Statistics on barcode length distributions, the number of valid reads passing this filter, and the number of discarded reads are reported. A list of all unique valid barcode sequences identified at this stage, along with their lengths and counts, is also generated.

## Stage 4: Reference Acquisition

SLICER determines the reference sequences to be used for alignment in one of two ways:

1.  **User-Provided Reference (`mapref`):**
    * If a FASTA file path is provided via the `mapref` parameter, SLICER uses these sequences as the reference for alignment.
2.  ***De Novo* Reference Prediction (`autoref`):**
    * If `mapref` is NOT provided, SLICER automatically predicts reference sequences from the filtered reads using one of two methods:
        * **Slope Method** (default, or if `autoref` is `slope`): See [[The Slope Method]] for details.
        * **Distance Method** (if `autoref` is `distance`): See [[The Distance Method]] for details.
    * The predicted references are saved in a FASTA file in the output directory.

## Stage 5: Alignment

1.  **Aligner:** SLICER uses **Minimap2** to align the processed (trimmed and filtered) reads against the acquired reference sequences (either user-provided or *de novo* predicted). Minimap2 is well-suited for aligning long, potentially error-prone reads.
2.  **Output Format:** The initial alignment output is typically in SAM format, which is then converted to BAM.

## Stage 6: Post-Alignment Processing

1.  **Sorting and Indexing:** The aligned BAM file is sorted and indexed using **SAMtools**. This is necessary for efficient downstream processing and visualization.
2.  **MAPQ Filtering (Optional):**
    * Users can specify a `mapq_threshold`. Reads with a Mapping Quality (MAPQ) score below this threshold are filtered out.
    * MAPQ scores reflect the confidence in an alignment; lower scores indicate ambiguity or potential mismapping. Filtering by MAPQ can help remove poorly aligned or multi-mapping reads.
3.  **Alignment Statistics (Qualimap):**
    * **Qualimap** is run on the aligned BAM files (both before and after MAPQ filtering, if applied) to generate comprehensive statistics on alignment quality, coverage, and other metrics. These reports are valuable for assessing the overall quality of the mapping.

## Stage 7: Read Deconvolution and Quantification

1.  **Splitting Alignments:** Using **BamTools**, the main aligned BAM file is split into multiple separate BAM files, one for each reference sequence to which reads were successfully mapped.
2.  **Barcode Re-Parsing and Quantification per Reference:**
    * For each reference-specific BAM file, SLICER re-identifies and extracts barcode sequences from the aligned reads (using the known `LFS_end` and `RFS_start` positions relative to the reference construct structure).
    * It then counts the occurrences of all unique barcode sequences found mapping to that specific reference.
3.  **Final Report Generation:**
    * The barcode counts for each reference are initially reported in separate files.
    * These are then merged into a single final summary report. This report lists each reference sequence (or its identifier) and all unique barcode sequences that mapped to it, along with their respective counts. This provides the final quantification of constructs associated with each reference.

This workflow ensures that reads are rigorously filtered and accurately assigned, allowing for reliable quantification of different constructs within your complex library.
