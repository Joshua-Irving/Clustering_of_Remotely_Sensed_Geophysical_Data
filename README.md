# k-means Clustering of Remotely Sensed Geophysical Data
## Overview
This repository contains Python scripts for applying k-means clustering to magnetic, gravity and radiometric datasets to identify domains with similar geophysical characteristics and support geological interpretation.

The workflow covers data preparation, selection of the number of clusters (k), k-means clustering, cluster characterisation and principal component analysis (PCA). It provides a reproducible, quantitative approach to investigating geological boundaries, spatial relationships and subsurface structures across different study areas.

Developed by Joshua Irving, Angela Rodrigues & Peter Betts at Monash University

## Contents 
The repository contains five Jupyter Notebooks organised into the following processing stages:

- 1_Resampling_Data
    - Resamples and aligns magnetic, gravity and radiometric rasters to a consistent spatial grid and combines them into a single dataframe.

- 2_Determining_k_Scores
    - Evaluates clustering performance using the elbow method, silhouette score, Calinski–Harabasz index and Davies–Bouldin index to assist in        selecting the number of clusters (k).

- 3_k-means_Clustering
    - Applies k-means clustering to standardised and weighted geophysical datasets and exports the resulting clusters as CSV and raster files.

- 4_Cluster_Analysis
    - Characterises the resulting clusters through geophysical response distributions, cluster adjacency, surrounding relationships and
      geological overlap.

- 5_Principal_Component_Analysis
    - Applies PCA to unweighted standardised geophysical features to investigate feature contributions, cluster separation and relationships          within the multivariate dataset.
## Required Python Libraries 
The workflow requires Python 3, JupyterLab and the following libraries:
- GDAL (osgeo)
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Yellowbrick
- SciPy
- GeoPandas
- Rasterio
- ipympl
The Python standard libraries os, pathlib and collections are also used but do not require separate installation.
## How to Use
1. Download the repository
   - Clone or download the repository from GitHub and open the Jupyter Notebooks in JupyterLab.
2. Prepare the geophysical datasets
   - Prepare the magnetic, gravity and radiometric raster datasets, including any filtering and derivative calculations required for the study
     area.
   - Place the input rasters in 1_Resampling_Data/Input/.
3. Configure the notebooks
   - Each notebook contains a User Configuration section where relevant parameters can be adjusted, including:
   - Input raster filenames and spatial resolution.
   - Geophysical features and their relative weights.
   - Number of clusters (k).
   - Input features and processing parameters may vary depending on the study area and research objectives. The supplied workflow expects the        nine geophysical features specified in the notebooks.
4. Run the notebooks
   - Run the notebooks in numerical order, beginning with data resampling and progressing through clustering and subsequent analysis.
   - The number of clusters and feature weights used for the final clustering should be consistent with those evaluated during cluster
     selection.
   - The cluster analysis and PCA notebooks can be run independently once the clustered datasets have been generated.
5. Access the results
   - Processed datasets, figures and statistical tables are automatically saved in the corresponding notebook's Output folder.
## Additional Notes
 - The scripts use relative file paths. Each notebook should be run with its corresponding folder as the working directory.
 - Input rasters should have valid spatial referencing and compatible geophysical features.
 - The geological overlap analysis requires an additional geological polygon shapefile, specified in 4_Cluster_Analysis/Input/, with an
   attribute identifying the geological groups.
-  The workflow uses geophysical similarity to identify clusters. Geological interpretations should be evaluated alongside existing mapping,
   geophysical observations and geological expertise.
## Problems
Please report any bugs or feature requests by creating an issue in this GitHub repository.
