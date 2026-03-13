# StatQuest: MDS and PCoA in R

## Source Information
- **Title:** StatQuest: MDS and PCoA in R
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** R Programming, `cmdscale()`, `dist()`

---

## Overview

Generating PCoA (Classical MDS) plots in R is extremely fast using the built-in `cmdscale()` function.

---

## 1. Creating the Distance Matrix

If you start with raw data but want to run MDS, you first have to convert your raw data into a Distance Matrix using the `dist()` function.

```R
# Calculate the Euclidean distance between all rows
# (Make sure samples are rows, genes/features are columns!)
data_matrix <- dist(my_data)
```

Alternatively, you might just load a pre-computed distance matrix from a biology software output (like a DNA Sequence Alignment tool).

---

## 2. Running Classical MDS (PCoA)

The function for Classical Multi-Dimensional Scaling in R is `cmdscale()`.
- "c" = Classical
- "mds" = Multi-Dimensional Scaling
- "cale" = ...cale.

```R
# Set 'eig=TRUE' so we can extract the eigenvalues to make a Scree Plot!
# k=2 tells it to generate a 2D output (X and Y coordinates)
mds_result <- cmdscale(data_matrix, eig=TRUE, k=2)

# The X and Y coordinates for plotting are stored in $points
x_coords <- mds_result$points[,1]
y_coords <- mds_result$points[,2]
```

---

## 3. Creating the Scree Plot

Just like in PCA, we want to know how much variation our 2D graph is actually capturing. Are we seeing the whole truth, or a distorted shadow? We calculate this using the eigenvalues!

```R
# Extract eigenvalues
eigenvalues <- mds_result$eig

# If any eigenvalues are negative (math artifact), correct them to 0 or drop them.
eigenvalues[eigenvalues < 0] <- 0

# Calculate percentage of variation
mds_var_perc <- round(eigenvalues / sum(eigenvalues) * 100, 1)

# Plot the Scree Plot
barplot(mds_var_perc,
        main="MDS Scree Plot",
        xlab="MDS Coordinate",
        ylab="Percent Variation")
```

---

## 4. Plotting the PCoA Data

We map our points using `ggplot2`, identical to the PCA workflow.

```R
library(ggplot2)

plot_data <- data.frame(Sample=rownames(my_data), 
                        X=x_coords, 
                        Y=y_coords)

ggplot(data=plot_data, aes(x=X, y=Y, label=Sample)) +
  geom_text() +
  xlab(paste("MDS1 - ", mds_var_perc[1], "%", sep="")) +
  ylab(paste("MDS2 - ", mds_var_perc[2], "%", sep="")) +
  theme_bw() +
  ggtitle("My Awesome PCoA Graph!")
```

---

## Summary
- Convert raw data to distances using `dist()` (if necessary).
- Run the math using `cmdscale(data, eig=TRUE, k=2)`.
- Extract the eigenvalues to build a Scree plot to prove your graph is accurate.
- Extract the `points` array to plot your beautiful 2D scatterplot!
