
# Chapter: R 

## Introduction

R is a programming language widely used in bioinformatics for statistical analysis, data manipulation, and visualization. One of its major applications is differential gene expression (DGE) analysis, which allows researchers to identify genes that are expressed differently between biological conditions.

This chapter introduces fundamental R commands, data management techniques, and a basic workflow for RNA-seq differential expression analysis.

---

## 1. Getting Started with R

RStudio provides an integrated development environment for writing, executing, and organizing R scripts.

### Common commands

| Command | Function |
|---|---|
| `getwd()` | Displays the current working directory |
| `setwd()` | Changes the working directory |
| `list.files()` | Lists files in the working directory |
| `ls()` | Displays objects in the environment |
| `head()` | Displays the first six rows |
| `tail()` | Displays the last six rows |
| `dim()` | Displays the dimensions of a dataset |
| `str()` | Displays the structure of an object |
| `summary()` | Provides descriptive information |
| `help()` | Opens documentation for a function |

Example:

```r
getwd()
list.files()
```

These commands help ensure that R is accessing the correct directory and input files.

### Useful keyboard shortcuts

| Shortcut (Mac) | Function |
|---|---|
| Command + Enter | Run selected code or current line |
| Command + Shift + C | Comment or uncomment code |
| Option + - | Insert the assignment operator |
| Command + S | Save the current script |

---

## 2. Variables and Data Structures

Variables are used to store information in R. The assignment operator `<-` assigns a value to an object.

```r
gene <- "TP53"
expression <- 250
condition <- "Treatment"
```

### Vectors

Vectors store multiple values of the same basic data type.

```r
counts <- c(120, 250, 180, 320)

mean(counts)
max(counts)
min(counts)
```

### Data frames

Data frames organize information into rows and columns and can contain different data types.

```r
genes <- data.frame(
  Gene = c("TP53", "BRCA1", "GAPDH"),
  Control = c(100, 200, 500),
  Treatment = c(300, 150, 510)
)

head(genes)
```

Data frames are particularly useful for organizing biological measurements and experimental metadata.

---

## 3. Importing and Exploring Biological Data

Biological datasets are frequently distributed as CSV or tab-separated files.

```r
data <- read.csv("data.csv")

head(data)
dim(data)
str(data)
summary(data)
```

For tab-separated files:

```r
data <- read.delim("data.txt")
```

### Accessing specific data

```r
data[1, ]       # First row
data[, 2]       # Second column
data[1:5, ]     # First five rows
data$Gene       # Column named Gene
```

Unlike Python, indexing in R starts at 1.

### Handling missing values

Missing observations are commonly represented as `NA`.

```r
is.na(data)
sum(is.na(data))
```

When calculating descriptive statistics:

```r
mean(data$Expression, na.rm = TRUE)
```

Missing values should be investigated before removal because they may contain important information about data quality.

---

## 4. Installing and Loading Packages

R packages extend the functionality of the language.

Packages from CRAN can be installed using:

```r
install.packages("ggplot2")
library(ggplot2)
```

Bioconductor provides specialized packages for biological data analysis.

```r
install.packages("BiocManager")

BiocManager::install("edgeR")
BiocManager::install("limma")

library(edgeR)
library(limma)
```

Packages generally need to be installed only once but loaded again when starting a new R session.

---

## 5. Introduction to Differential Gene Expression

Differential gene expression analysis identifies genes whose expression levels differ significantly between experimental conditions.

Examples include:

- Healthy versus diseased tissue.
- Infected versus uninfected cells.
- Treatment versus control.
- Wild-type versus mutant organisms.

### Required input

A typical RNA-seq differential expression analysis requires:

1. A raw gene count matrix.
2. Sample metadata describing experimental conditions.

In a count matrix, rows represent genes and columns represent biological samples.

| Gene | Control_1 | Control_2 | Treatment_1 | Treatment_2 |
|---|---:|---:|---:|---:|
| Gene_A | 120 | 135 | 450 | 480 |
| Gene_B | 500 | 490 | 510 | 505 |
| Gene_C | 350 | 330 | 80 | 95 |

This is an illustrative dataset rather than experimental data.

---

## 6. Creating a DGEList Object

The edgeR package provides tools for analyzing RNA-seq count data.

```r
library(edgeR)

counts <- read.csv(
  "counts.csv",
  row.names = 1
)

group <- factor(
  c("Control", "Control",
    "Treatment", "Treatment"),
  levels = c("Control", "Treatment")
)

dge <- DGEList(
  counts = counts,
  group = group
)
```

The DGEList object stores the count matrix, experimental groups, and information about sequencing libraries.

The group labels must match the order of samples in the count matrix.

---

## 7. Filtering Lowly Expressed Genes

Genes with very low expression may provide insufficient information for reliable statistical analysis.

```r
keep <- filterByExpr(dge)

dge <- dge[
  keep, ,
  keep.lib.sizes = FALSE
]
```

Filtering reduces the number of uninformative genes and improves the efficiency of downstream statistical testing.

---

## 8. Normalization

RNA-seq samples may differ in sequencing depth and library composition.

For example, one sample may contain twice as many sequencing reads as another. A gene could therefore have more raw counts without actually having higher relative expression.

The Trimmed Mean of M-values (TMM) method estimates normalization factors to account for differences in library composition.

```r
dge <- calcNormFactors(
  dge,
  method = "TMM"
)

dge$samples
```

TMM normalization adjusts effective library sizes rather than directly replacing the raw count matrix.

Gene length normalization is generally unnecessary for differential expression analysis because the same gene is compared across experimental conditions.

---

## 9. Exploratory Data Analysis

Multidimensional scaling (MDS) plots allow researchers to visualize similarities and differences between biological samples.

```r
plotMDS(
  dge,
  col = as.integer(group)
)
```

Samples with similar expression profiles are expected to cluster together.

Unexpected clustering may indicate biological variation, technical problems, or batch effects.

---

## 10. Differential Expression Using limma-voom

The voom method estimates the relationship between expression magnitude and variability and generates precision weights for linear modeling.

### Create the design matrix

```r
design <- model.matrix(~ group)

design
```

The design matrix represents the experimental conditions included in the statistical model.

### Apply voom transformation

```r
library(limma)

v <- voom(
  dge,
  design,
  plot = TRUE
)
```

### Fit the statistical model

```r
fit <- lmFit(v, design)
fit <- eBayes(fit)
```

### Extract differential expression results

```r
results <- topTable(
  fit,
  coef = "groupTreatment",
  number = Inf,
  adjust.method = "BH"
)

head(results)
```

The coefficient compares the treatment group against the control group.

---

## 11. Interpreting Differential Expression Results

Important columns in the results table include:

| Column | Interpretation |
|---|---|
| logFC | Log2 fold change |
| AveExpr | Average log2 expression |
| P.Value | Unadjusted p-value |
| adj.P.Val | Multiple-testing-adjusted p-value |
| t | Moderated t-statistic |

### Log2 fold change

- logFC = 1: Twofold increase in expression.
- logFC = -1: Twofold decrease in expression.
- logFC = 0: No estimated change.

### False discovery rate

RNA-seq analysis involves thousands of statistical tests. Multiple-testing correction helps control false discoveries.

```r
significant <- subset(
  results,
  adj.P.Val < 0.05 &
  abs(logFC) >= 1
)
```

These thresholds are common examples and should be selected according to the experimental question.

---

## 12. Volcano Plot

A volcano plot combines the magnitude of gene expression changes with statistical significance.

```r
library(ggplot2)

results$Status <- "Not significant"

results$Status[
  results$adj.P.Val < 0.05 &
  results$logFC >= 1
] <- "Upregulated"

results$Status[
  results$adj.P.Val < 0.05 &
  results$logFC <= -1
] <- "Downregulated"

ggplot(
  results,
  aes(
    x = logFC,
    y = -log10(
      pmax(adj.P.Val, .Machine$double.xmin)
    ),
    color = Status
  )
) +
  geom_point(alpha = 0.6) +
  geom_vline(
    xintercept = c(-1, 1),
    linetype = "dashed"
  ) +
  geom_hline(
    yintercept = -log10(0.05),
    linetype = "dashed"
  ) +
  scale_color_manual(
    values = c(
      "Upregulated" = "red",
      "Downregulated" = "blue",
      "Not significant" = "gray"
    )
  ) +
  theme_minimal() +
  labs(
    title = "Differential Gene Expression",
    x = "Log2 Fold Change",
    y = "-Log10 Adjusted P-value"
  )
```

Genes on the right have higher expression in the treatment condition, whereas genes on the left have lower expression.

---

## 13. Exporting Results

Results can be exported for further analysis or scientific reporting.

```r
write.csv(
  results,
  "DGE_results.csv"
)

write.csv(
  significant,
  "significant_genes.csv"
)

ggsave(
  "volcano_plot.pdf",
  width = 7,
  height = 5
)
```

---

## 14. Best Practices

- Keep raw data separate from processed data.
- Use meaningful variable names.
- Document code with comments.
- Verify sample names and experimental groups.
- Inspect data before performing statistical tests.
- Use biological replicates.
- Record package versions.
- Interpret statistical significance alongside biological relevance.

```r
sessionInfo()
```

## Saving and Loading R Objects

R allows you to save objects so you can use them again later without repeating your work.

```r
counts <- c(120, 250, 180, 320)

saveRDS(counts, "counts.rds")
counts <- readRDS("counts.rds")
```

The `saveRDS()` function saves one object, while `save()` can save multiple objects at once.

```r
save(counts, file = "counts.RData")
load("counts.RData")
```

The `readRDS()` function allows you to assign the saved object to a variable, while `load()` restores objects with their original names.

### Saving a DGEList Object

After creating a DGEList object, it can be saved and loaded again for later analysis.

```r
saveRDS(dge, "dge.rds")
dge <- readRDS("dge.rds")
```

This helps researchers continue their differential gene expression analysis without having to repeat earlier steps.

## 15. Getting Help in R

If you forget how a command works, R has built-in tools that can help.

```r
?mean
example(mean)
```

The `?` opens the documentation for a command, while `example()` shows examples of how to use it.

This is helpful when learning new commands or figuring out how a function works.
## Sorting Data in R

Sorting helps organize data from smallest to largest or largest to smallest.

```r
counts <- c(120, 350, 80, 250)

sort(counts)
sort(counts, decreasing = TRUE)
```

The `sort()` function sorts individual values, while `order()` can be used to sort rows in a data frame.

```r
genes[order(genes$Control), ]
```

This is useful when organizing genes based on their expression levels.

