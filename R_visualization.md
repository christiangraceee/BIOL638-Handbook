# Visualizing Gene-Expression Results in R

Visualization helps identify expression patterns and important genes.

## Create a Scatter Plot

A scatter plot can compare expression values between two samples.

```r
plot(
  log_counts[, 1],
  log_counts[, 2],
  xlab = "Sample 1",
  ylab = "Sample 2",
  main = "Expression Comparison"
)
```

## Create a Volcano Plot

A volcano plot displays statistical significance and fold change.

```r
results$minus_log10_p <- -log10(results$adjusted_p_value)

plot(
  results$log2_fold_change,
  results$minus_log10_p,
  xlab = "Log2 Fold Change",
  ylab = "-Log10 Adjusted P-Value",
  main = "Differential-Expression Results",
  pch = 19
)
```

Genes farther from the center and higher on the plot often have larger changes and stronger statistical evidence.

## Highlight Significant Genes

```r
results$significant <- "Not significant"

results$significant[
  results$adjusted_p_value < 0.05 &
  results$log2_fold_change > 1
] <- "Upregulated"

results$significant[
  results$adjusted_p_value < 0.05 &
  results$log2_fold_change < -1
] <- "Downregulated"

plot(
  results$log2_fold_change,
  results$minus_log10_p,
  col = results$significant,
  xlab = "Log2 Fold Change",
  ylab = "-Log10 Adjusted P-Value",
  main = "Significant Differential Expression",
  pch = 19
)
```

## Create a Heatmap

A heatmap displays expression values across genes and samples.

```r
top_genes <- order(results$adjusted_p_value)[1:20]

heatmap(
  as.matrix(log_counts[top_genes, ]),
  scale = "row",
  main = "Top Differentially Expressed Genes"
)
```

## Save a Plot

```r
pdf("expression_plot.pdf")

plot(
  log_counts[, 1],
  log_counts[, 2],
  xlab = "Sample 1",
  ylab = "Sample 2",
  main = "Expression Comparison"
)

dev.off()
```

## Useful Tips

- Label axes clearly.
- Use descriptive plot titles.
- Record filtering and significance thresholds.
- Save figures with informative filenames.
- Check whether samples cluster according to their biological condition.
