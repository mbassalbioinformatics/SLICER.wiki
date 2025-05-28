# Installation

Follow these steps to install SLICER and its dependencies.

## RECOMMENDED

The SLICER installer is written to automatically install all required dependencies into a conda/miniconda environment based on your name selection (default is slicer).  This is the RECOMMENDED way to install SLICER as we do all the work for you effectively.

To setup SLICER, simply, clone the repo
```bash
git clone https://github.com/mbassalbioinformatics/slicer.git
cd slicer
```

Then setup SLICER with the provided installer.
```bash
python slicer_installer.py
```

Now follow the prompts and away you go.


IFFFFFF.... however you would like to install SLICER manually, then follow the following... (otherwise you're done here 👍 )


## Prerequisites for installing SLICER manually

Before installing SLICER, ensure you have the following software installed and accessible in your system's PATH. Below are the conda url's but you can setup the tools by manually downloading from each developers page/github. If installing SLICER under Windows, then it _**must**_ be installed in the Windows Subystem for Linux (WSL2). SLICER does not run natively in Windows.

1.  **Python:** Version 3.7 or higher. You can check your Python version by running `python --version` or `python3 --version`.
2.  **Minimap2:** A versatile sequence alignment program.
    * Installation instructions: [minimap2](https://anaconda.org/bioconda/minimap2)
3.  **SAMtools:** A suite of programs for interacting with high-throughput sequencing data.
    * Installation instructions: [samtools/](https://anaconda.org/bioconda/samtools)
4.  **BamTools:** A C++ API and toolkit for analyzing and managing BAM files.
    * Installation instructions: [bamtools](https://anaconda.org/bioconda/bamtools)
5.  **Qualimap:** A platform-independent application to facilitate the quality control of alignment sequencing data.
    * Installation instructions: [Qualimap2](http://qualimap.bioinfo.cipf.es/doc_html/installation.html)

## SLICER Installation Steps

1.  **Clone the SLICER Repository:**
    Open your terminal and run:
    ```bash
    git clone [https://github.com/mbassalbioinformatics/slicer.git](https://github.com/mbassalbioinformatics/SLICER.git)
    cd slicer
    ```


2.  **Create a Virtual Environment (Recommended):**
    It's good practice to use a virtual environment to manage project-specific dependencies.
    ```bash
    python3 -m venv slicer_env
    source slicer_env/bin/activate  # For Linux/macOS
    ```

3.  **Install Python Dependencies:**
    SLICER relies on several Python libraries. These need to be installed manually.
    ```bash
    pip install -r requirements.txt # the requirements.txt file can be found in the appropriate folder.
    ```
    
## Testing the Installation

After installation, you can try running SLICER with its help flag to ensure the script is executable:
```bash
python slicer.py --help
```