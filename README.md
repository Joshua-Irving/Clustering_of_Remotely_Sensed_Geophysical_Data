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

## Installation and quickstart

Clone or download the repository from GitHub. You can do this in Anaconda prompt:

```git clone https://github.com/Joshua-Irving/Clustering_of_Remotely_Sensed_Geophysical_Data.git```

Before running the Jupyter notebooks, please install a new conda environment with the following packages:

```conda create -n geophys_cluster -c conda-forge python=3.12 gdal numpy pandas matplotlib seaborn scikit-learn yellowbrick scipy geopandas rasterio ipympl jupyter jupyterlab```

then activate the new environment:

```conda activate geophys_cluster```

navigate to the main folder, eg., 

```cd documents/github/Clustering_of_Remotely_Sensed_Geophysical_Data```

and start jupyter notebook:

```jupyter notebook```

## How to Use

### 1) Run the notebooks
   - Run the notebooks in numerical order, beginning with data resampling and progressing through clustering and subsequent analysis.
   - The number of clusters and feature weights used for the final clustering should be consistent with those evaluated during cluster
     selection.
   - The cluster analysis and PCA notebooks can be run independently once the clustered datasets have been generated.
### 2) Access the results
   - Processed datasets, figures and statistical tables are automatically saved in the corresponding notebook's Output folder.
## Additional Notes
 - The scripts use relative file paths. 
 - If using with your own data, Input rasters should have valid spatial referencing and compatible geophysical features.
 - The geological overlap analysis requires an additional geological polygon shapefile, specified in 4_Cluster_Analysis/Input/, with an
   attribute identifying the geological groups.
-  The workflow uses geophysical similarity to identify clusters. Geological interpretations should be evaluated alongside existing mapping,
   geophysical observations and geological expertise.
## Citation
If you use this code, please cite the following:

    Irving, J., Rodrigues, A. and Betts, P. (2026) ‘k-means Clustering of Remotely Sensed Geophysical Data’. Zenodo. Available at: https://doi.org/10.5281/zenodo.24736966

## Problems
Please report any bugs or feature requests by creating an issue in this GitHub repository.
