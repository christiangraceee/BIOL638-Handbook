# Visualizing Gene-Expression Results in R

Visualization helps identify expression patterns and important genes.

## Create a Scatter Plot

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
results$minus_log10_p <- -log10(results$adj.P.Val)

plot(
  results$logFC,
  results$minus_log10_p,
  xlab = "LogFC",
  ylab = "-Log10 Adjusted P-Value",
  main = "Differential-Expression Results",
  pch = 19
)
```

## Highlight Significant Genes

```r
results$significant <- "Not significant"

results$significant[
  results$adj.P.Val < 0.05 &
  results$logFC > 1
] <- "Upregulated"

results$significant[
  results$adj.P.Val < 0.05 &
  results$logFC < -1
] <- "Downregulated"

color_map <- c(
  "Not significant" = "gray",
  "Upregulated" = "red",
  "Downregulated" = "blue"
)

point_colors <- unname(color_map[results$significant])

plot(
  results$logFC,
  results$minus_log10_p,
  col = point_colors,
  xlab = "LogFC",
  ylab = "-Log10 Adjusted P-Value",
  main = "Significant Differential Expression",
  pch = 19
)

legend(
  "topright",
  legend = names(color_map),
  col = color_map,
  pch = 19
)
```

## Create a Heatmap

The row names of `results` and `log_counts` should contain matching gene identifiers.

```r
top_gene_ids <- rownames(results)[
  order(results$adj.P.Val)[1:20]
]

top_gene_ids <- intersect(
  top_gene_ids,
  rownames(log_counts)
)

heatmap(
  as.matrix(log_counts[top_gene_ids, , drop = FALSE]),
  scale = "row",
  main = "Top Differentially Expressed Genes"
)
```

Selecting genes by identifier helps ensure that the correct genes are matched to the expression matrix.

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
- Use explicit colors for significance categories.
- Select genes by identifiers when matching results to expression matrices.
- Save figures with informative filenames.
