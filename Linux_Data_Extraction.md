# Extracting and Processing Biological Data in Linux

Biological datasets frequently contain tab-separated columns representing gene identifiers, expression measurements, and statistical results. Linux provides several tools for extracting and processing these data directly from the terminal.

## Example Dataset

| Gene | logFC | FDR |
|---|---:|---:|
| TP53 | 2.5 | 0.001 |
| BRCA1 | -1.8 | 0.020 |
| GAPDH | 0.1 | 0.850 |

The following examples assume that the dataset is saved as a tab-separated file named results.tsv.

## Extract Specific Columns

```bash
cut -f 1 results.tsv
```

This extracts the first column containing gene identifiers.

```bash
cut -f 1,3 results.tsv
```

This extracts gene identifiers and FDR values.

## Filter Significant Genes

```bash
awk -F '\t' 'NR == 1 || $3 < 0.05' results.tsv
```

This preserves the header and displays genes with an FDR below 0.05, assuming the FDR column contains valid numerical values.

## Sort Genes by FDR

```bash
head -n 1 results.tsv
tail -n +2 results.tsv | sort -g -k3,3
```

This displays the header separately and sorts the remaining records according to their FDR values.

## Save Filtered Results

```bash
awk -F '\t' 'NR == 1 || $3 < 0.05' results.tsv > significant_genes.tsv
```

The greater-than symbol redirects the output into a new file.

## Useful Commands

| Command | Function |
|---|---|
| `cut` | Extract selected columns |
| `awk` | Filter and process structured data |
| `sort` | Sort records |
| `head` | Display the beginning of a file |
| `>` | Redirect output to a file |

## Bioinformatics Applications

These commands allow researchers to quickly inspect differential gene expression results, filter statistical outputs, and prepare biological datasets for further analysis in R or Python.
