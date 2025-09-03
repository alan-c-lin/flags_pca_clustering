# Figures

This folder contains exported plots from the `flags_pca_clustering` project for easy reference: 

- `figure1_numerical_histograms.png` — Histograms showing the distributions for each numerical feature in the dataset.
- `figure2_mainhue_bar.png` — Bar chart showing the counts for the `mainhue` feature.
- `figure3_topleft_bar.png` - Bar chart showing the counts for the `topleft` feature.
- `figure4_botright_bar.png` - Bar chart showing the counts for the `botright` feature.
- `figure5_correlation_heatmap.png` - Heatmap of the correlation matrix between features in our dataset, with strong positive correlations darker red and strong negative correlations darker blue.
- `figure6_variance_line.png` - Line graph showing cumulative explained variance as a function of the number of principal components, with a reference line indicating the number of principal components necessary to achieve at least 90% cumulative explained variance.
- `figure7_pca_scatter_interactive.png` - Interactive scatter plot of countries projected onto the first two principal components. Points are color-coded by the selected categorical feature, and tooltips show the country name, feature value, and PC1/PC2 loadings.^1
- `figure8_elbow_line.png` - Line chart showing the inertia score as a function of number of clusters $k$. 
- `figure9_silhouette_line.png` - Line chart showing the silhouette score as a function of number of clusters $k$.
- `figure10_kmeans_clusters_interactive.png` - Interactive scatter plots of countries projected onto the first two principal components. Points are color-coded by the selected cluster groupings ($k=2$ on the left, $k=9$ on the right), and tooltips show the country name and cluster number.^1

All plots are also embedded in the Jupyter Notebook outputs (`.ipynb`, `.html`, and `.pdf`).

^1 Each figure is provided in both **interactive HTML** and **static PNG** formats. The HTML files preserve interactivity, such as tooltips and zooming, for exploring the data, while the PNG files are static snapshots suitable for quick reference, embedding in notebooks, PDFs, or README previews.