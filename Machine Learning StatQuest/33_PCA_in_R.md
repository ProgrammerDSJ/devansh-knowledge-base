# StatQuest: PCA in R

## Source Information
- **Title:** StatQuest: PCA in R
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** R Programming, prcomp(), Data Visualization

---

## Overview

Performing PCA in R is incredibly straightforward thanks to the built-in `prcomp()` function.

---

## 1. Processing and Running PCA

In R, data usually needs to be formatted with Samples as Rows and Variables (Genes) as Columns.
We use the `prcomp()` function.

```R
# Make sure data has samples as rows
# The 'scale=TRUE' argument is CRITICAL (See Video 32!)
pca_result <- prcomp(my_data, scale=TRUE)

# View a basic summary
summary(pca_result)
```

The output gives us:
- **Standard deviation:** Used to calculate eigenvalues.
- **Proportion of Variance:** Tells you exactly what % of the variation PC1, PC2, etc., capture!
- **Cumulative Proportion:** PC1 + PC2 + ... (You want to find where this hits ~80-90%).

---

## 2. Making a Scree Plot

A Scree plot visually displays the Variance captured by each Principal Component. We can extract this data manually and plot it using base R or `ggplot2`.

```R
# Calculate variance for each component (Square the Standard Deviation)
pca_var <- pca_result$sdev^2

# Calculate percentage
pca_var_perc <- round(pca_var / sum(pca_var) * 100, 1)

# Plot it
barplot(pca_var_perc, 
        main="Scree Plot", 
        xlab="Principal Component", 
        ylab="Percent Variation")
```

---

## 3. Creating the Beautiful 2D Scatterplot

The actual coordinates for placing the Samples on the PC1 and PC2 axes are stored in `pca_result$x`.

```R
# Extract X and Y coordinates
plot_data <- data.frame(Sample = rownames(pca_result$x),
                        X = pca_result$x[,1],
                        Y = pca_result$x[,2])

# Plot using ggplot2
library(ggplot2)
ggplot(data=plot_data, aes(x=X, y=Y, label=Sample)) +
  geom_text() +
  xlab(paste("PC1 - ", pca_var_perc[1], "%", sep="")) +
  ylab(paste("PC2 - ", pca_var_perc[2], "%", sep="")) +
  theme_bw() +
  ggtitle("My PCA Graph!")
```

---

## 4. Extracting the Loading Scores

If PC1 successfully separates your Normal Mice from your Mutant Mice on the X-axis, you will want to know *which exactly Genes* caused that separation! 
We look at the **Loading Scores** in `pca_result$rotation`.

```R
# Get loading scores for PC1
loading_scores <- pca_result$rotation[,1]

# Sort by absolute value to find the most influential genes
gene_scores <- abs(loading_scores)
gene_scores_ranked <- sort(gene_scores, decreasing=TRUE)

# Display the Top 10 most influential genes on PC1!
names(gene_scores_ranked[1:10])
```

---

## Summary
- Use `prcomp(data, scale=TRUE)` to run the matrix math.
- Use `sdev^2` to generate a **Scree Plot** and prove PC1/PC2 capture the majority of your dataset's variance.
- Plot `pca_result$x` to see the 2D clusters.
- Sort `pca_result$rotation` to reverse-engineer which original variables drove the clusters apart!
