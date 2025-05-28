# Background
SLICER operates based on several given variables which can be provided directly through flags and arguments in command line or by providing them in a form of tab-separated file such as what we can see in the configuration table. Besides the mandatory input file, output directory and file prefix, SLICER requires users to provide the end of the Left Flanking Sequence (“lfs”), the full Right Flanking Sequence (“rfs”), and the start of the Right Backbone Sequence (“rbs”). “mapref” can optionally be provided by users whenever the construct sequences are available to be used as the mapping reference. “autoref” determines the reference prediction method SLICER uses whenever the mapping reference is not provided by the user. “slen” determines the length of base matches when SLICER parses for the four identifier elements (LFS_end, RFS_start, RFS_end, and RBS_start), which naturally should not exceed the length of the provided “lfs”, “rfs”, or “rbs”. Finally, since SLICER relies heavily on multi-core processing to efficiently process sizeable PacBio/ONT data, users may want to manually determine how many CPU cores they want SLICER to put to work. 

# Just get me going OK!

Fine fine fine fine fine...

Once SLICER is installed, the quickest way to run SLICER is with the following command

```bash
# conda activate slicer
python slicer.py --arglist <config.tsv / config.txt>
```

## Configuration File (Recommended)

Using a configuration file is the recommended way to run SLICER, especially for complex analyses or to ensure reproducibility. The configuration file is a tab-separated values (TSV) / tab-delimited (TXT) file.

* **Argument:** Specify the path to this file using the `--arglist /path/to/your_config.tsv` or `--config_file /path/to/your_config.txt` option when running SLICER.

### Configuration File Parameters:

| Parameter         | Description                                                                                                                               | Example Value                               | Required? |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|-----------|
| `input`           | Path to the input PacBio sequencing file (.ubam or .fq.gz).                                                                               | `/data/pacbio_reads.fq.gz`                  | Yes       |
| `outdir`          | Path to the directory where SLICER will save all output files. If it doesn't exist, SLICER will attempt to create it.                     | `/results/slicer_run1/`                     | Yes       |
| `setname`         | A prefix string that will be used for naming output files. Helps in organizing multiple runs.                                             | `experiment_A`                              | Yes       |
| `mapref`          | (Optional) Path to a FASTA file containing reference sequences for mapping. If provided, SLICER will perform reference-based analysis.    | `/refs/construct_references.fasta`          | No        |
| `autoref`         | (Optional) Specifies the *de novo* reference prediction method if `mapref` is NOT provided. Options: `slope` or `distance`. Default: `slope`. | `distance`                                  | No        |
| `thread`          | Number of CPU cores SLICER should use for parallel processing tasks.                                                                      | `16`                                        | No (default: 1) |
| `config`          | **[IMPORTANT]** Defines the structural configuration of the library being analyzed. Currently, SLICER primarily supports one main configuration (Design 1 from manuscript Figure 1). Set to `1`. Future versions might support more designs. | `1`                                         | Yes       |
| `lfs_sequence`    | The **full sequence** of the Left Flanking Sequence (LFS) that is expected immediately upstream of your barcode.                          | `GTAATGTGGAAAGGACGAAACACCGCACCG`            | Yes       |
| `rfs_sequence`    | The **full sequence** of the Right Flanking Sequence (RFS) that is expected between your barcode and core sequence.                       | `GTTTCTTGAAAAAGTGGCACCGAGTCGGTA`            | Yes       |
| `rbs_sequence`    | The **full sequence** (or at least the starting portion) of the Right Backbone Sequence (RBS) expected immediately downstream of your core sequence. | `AGGAGCCACCATGGCCCCAAAGAAGAAGCG`            | Yes       |
| `slen`            | The **length (in base pairs)** of the short anchor motifs SLICER will search for at the ends/starts of the `lfs_sequence`, `rfs_sequence`, and `rbs_sequence`. This value defines the exact match length for `LFS_end`, `RFS_start`, `RFS_end`, and `RBS_start`. | `20`                                        | Yes       |
| `min_barcode_len_factor` | (Optional) Factor to determine minimum barcode length relative to mode (mode * factor). Default: `0.75`. | `0.8`                                       | No        |
| `max_barcode_len_factor` | (Optional) Factor to determine maximum barcode length relative to mode (mode * factor). Default: `1.5`. | `1.2`                                       | No        |
| `mapq_threshold`  | (Optional) Minimum MAPQ score to retain reads after alignment. Reads below this are discarded. Default: `0` (no filtering). | `20`                                        | No        |
| `hamming_dist_barcode` | (Optional) Max Hamming distance for barcode clustering in "distance" *de novo* method. Default: `1` or `2` (verify default). | `1`                                         | No        |
| `levenshtein_dist_core`| (Optional) Max Levenshtein distance for core sequence clustering in "distance" *de novo* method. Default: `5` or `10` (verify default). | `5`                                         | No        |


### Understanding Anchor Sequences and `slen`:

SLICER identifies key regions in your reads based on four anchor points derived from the sequences you provide:

1.  **`LFS_end`**: The last `slen` bases of your `lfs_sequence`.
    * Example: If `lfs_sequence` is `AGCTAGCTAGCTAGCTAGCT` and `slen` is `5`, `LFS_end` will be `TAGCT`.
2.  **`RFS_start`**: The first `slen` bases of your `rfs_sequence`.
    * Example: If `rfs_sequence` is `GATCGATCGATCGATCGATC` and `slen` is `5`, `RFS_start` will be `GATCG`.
3.  **`RFS_end`**: The last `slen` bases of your `rfs_sequence`.
    * Example: If `rfs_sequence` is `GATCGATCGATCGATCGATC` and `slen` is `5`, `RFS_end` will be `TCGATC`.
4.  **`RBS_start`**: The first `slen` bases of your `rbs_sequence`.
    * Example: If `rbs_sequence` is `TCGATCGATCGATCGATCGA` and `slen` is `5`, `RBS_start` will be `TCGAT`.

The region between `LFS_end` and `RFS_start` is considered the **Barcode**.
The region between `RFS_end` and `RBS_start` is considered the **Core Sequence**.

![SLICER Library Designs](https://private-user-images.githubusercontent.com/42388216/448502642-0ed6cac6-08bb-4761-bde1-4134805533e2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg0Njg4NjQsIm5iZiI6MTc0ODQ2ODU2NCwicGF0aCI6Ii80MjM4ODIxNi80NDg1MDI2NDItMGVkNmNhYzYtMDhiYi00NzYxLWJkZTEtNDEzNDgwNTUzM2UyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA1MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNTI4VDIxNDI0NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWFiZWFjZGYzMjYzNmE0MWNkNjk5ZjgzYzZhYmFmNjkxZWNhYzNmMDZjYzE4MTU2ODgxMGFiMzE2MjRkMzJlODUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.J2EpAZr6WP76sL-hL8vVeKMrxyrSk-uP8vCGXTDkb7A)

Ensure that `slen` is not longer than any of the provided `lfs_sequence`, `rfs_sequence`, or `rbs_sequence`. The `slen` should be long enough to be unique but short enough to be consistently found despite sequencing errors near the ends of elements.

### Example Configuration File (`config.tsv`):
```tsv
input	/path/to/pacbio_data.ubam
outdir	/output/my_slicer_run/
setname	my_sample
lfs_sequence	GTAATGTGGAAAGGACGAAACACCGCACCGTAGCATGACGACTGACGATCG
rfs_sequence	ACTGCTAGCATCGATCGATCGATCGATCGTTTCTTGAAAAAGTGGCACCGAGTCGGTAGACTAGCATGCATGCA
rbs_sequence	AGGAGCCACCATGGCCCCAAAGAAGAAGCGACTAGCTAGCATCGATGCATG
slen	20
thread	16
config	1
# mapref /path/to/references.fa  # Uncomment if using a reference
# autoref distance              # Uncomment to use distance method if no mapref