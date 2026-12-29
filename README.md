# NOMID whole-blood RNA-seq reanalysis (GSE196243)

Code and gene counts for a reanalysis of public whole-blood RNA-seq data from 19 untreated NOMID patients and 14 controls.

## Files

- `NOMID_blood_analysis.ipynb`: the full analysis (DESeq2, PCA, volcano plot, heatmap, GSEA, ORA and STRING network)
- `GSE196243_featureCounts.txt.gz`: gene counts for the 33 samples (compressed)
- `GSE196243_samples.tsv`: sample table (GEO and SRA accessions, group, sequencing run)
- `LICENSE`: MIT License

## How to run

1. Download all files into one folder.
2. Unzip the counts file, so that the folder contains `GSE196243_featureCounts.txt`:

   ```
   gunzip -k GSE196243_featureCounts.txt.gz
   ```

3. Install the packages (the notebook was run with Python 3.12):

   ```
   pip install jupyterlab numpy pandas matplotlib seaborn networkx scikit-learn pydeseq2==0.7.0 gseapy==1.3.2 ppi-net-builder
   ```

4. Open `NOMID_blood_analysis.ipynb` in JupyterLab and run all cells from top to bottom.

An internet connection is needed, because the gene sets and STRING interactions are downloaded while the notebook runs.

## Data source

- GEO: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE196243
- BioProject: https://www.ncbi.nlm.nih.gov/bioproject/PRJNA804023
- Original study: Lee Y, et al. J Clin Invest. 2022. https://doi.org/10.1172/JCI128808

## License

The code is released under the MIT License. The original sequencing data belong to the authors of GSE196243.
