
![](https://github.com/EdwinChingate/O2O/blob/main/Flowcharts/DarkFlowcharts/O2OData.svg)

## O2OData Function Documentation

The `O2OData` function is designed to analyze high-resolution mass spectrometry (HRMS) data from samples labeled with heavy oxygen. It focuses on identifying and characterizing pairs of signals representing the same molecule with and without heavy oxygen incorporation. The function systematically processes data from mzML files, applying a series of algorithms to detect these characteristic signal pairs and calculate relevant statistics, providing insights into heavy oxygen incorporation in chemical reactions or metabolic processes.

### Workflow and Function Calls

Here is a step-by-step breakdown of the operations performed by the `O2OData` function:

1.  **Dataset Iteration:** The function starts by iterating through each dataset name within a specified folder containing mzML files.
2.  **Data Loading and Preparation**: For each dataset:
    *   **`ChargeDataSet`**: This function loads the HRMS data from the corresponding mzML file.
    *   **`JoinSpectra`**: This function processes the loaded data by combining signals from consecutive mass spectra. It applies filters based on parameters like m/z range, retention time window, and intensity thresholds to prepare the data for the subsequent analysis.
3.  **O2O Feature Identification and Analysis:** If the prepared data meets specific criteria, the function calls the `O2Omachine` function to perform the core analysis of identifying and characterizing O2O pairs. This step involves complex mathematical and statistical operations, which are detailed in the separate documentation for the `O2Omachine` function.
4.  **Memory Management**: The function includes steps to manage memory usage by deleting variables that are no longer needed and invoking garbage collection.

### Functions Called by O2OData

The `O2OData` function directly calls the following functions:

*   **`ChargeDataSet`:** This function is responsible for loading the HRMS data from the designated mzML file. It takes the dataset name as input and returns a `DataSet` object containing the spectral data.
*   **`JoinSpectra`:**  This function preprocesses the spectral data, combining signals across consecutive spectra while adhering to specified filter parameters. It contributes to preparing the data for the subsequent analysis by `O2Omachine`.
*   [[O2Omachine]]: This function is the core analytical engine of the workflow. It takes the prepared signal data and executes a series of operations to identify, group, and statistically analyze potential O2O pairs.

### Parameters

*   **`Folder`**: Specifies the directory containing the mzML data files.
*   **`min_mz`, `max_mz`**: Define the m/z range to include in the analysis. Signals outside this range are ignored.
*   **`minInt`**: Sets the minimum intensity threshold for signals to be considered. Signals below this threshold are filtered out.
*   `**MinSignalsSpectra`**: Specifies the minimum number of signals required within a spectrum for processing. Spectra with fewer signals than this threshold are excluded from the analysis.
*   **`ML`**:  Specifies the MS level for analysis (e.g., 1 for MS1 data). This parameter allows targeting specific levels of mass spectrometry data.
*   **`MinDif`, `MaxDif`**: Define the expected mass difference range between unlabeled and labeled species, guiding the pairing process. Signal pairs with mass differences outside this range are unlikely to be considered O2O pairs.
*   **`min_RT`, `max_RT`**:  Set the retention time window for analysis. Signals with retention times outside this window are disregarded.
*   **`max_mz_Tol`**:  Defines the m/z tolerance for grouping signals during the adjacency matrix construction. It determines the maximum m/z difference allowed between two signals to be considered neighbors.
*   **`max_RT_Tol`**: Sets the RT tolerance for grouping signals in the adjacency matrix. Similar to `max_mz_Tol`, it determines the maximum RT difference allowed for two signals to be considered neighbors.
*   **`FeaturesNumber`**: Sets a limit on the maximum number of O2O features to identify.
*   **`MinSignals`**: Specifies the minimum number of signals required to constitute a valid O2O cluster. Clusters with fewer signals than this threshold are discarded.
*   **`MinIntKernel`**: Defines the minimum intensity threshold for an O2O cluster. Clusters with an intensity below this threshold are filtered out.
*   **`alpha`**: Sets the significance level used for statistical tests. This parameter determines the stringency of the statistical evaluation of potential O2O pairs.
*   **`MaxDeep`**:  Controls the depth of signal connection exploration during clustering.  A higher value allows for the exploration of more distant connections but increases computational cost.
*   **`SafetyFactor`**: Influences the selection of potential cluster centroids. This parameter fine-tunes the clustering process.
*   **`TheoricalDif`**: Represents the theoretical mass difference between unlabeled and heavy oxygen-labeled species. This value is crucial for assessing the likelihood of identified signal pairs being true O2O pairs.
*   **`MinNumberCandidatesClustering`**: Sets the minimum number of candidate signals required for cluster analysis.  Clusters with fewer candidates than this threshold are excluded from further analysis.

### Input Data

*   **mzML files**: The primary input data for `O2OData` is a set of mzML files, each containing HRMS data for a sample. These files contain the raw spectral data, including m/z values, intensities, and retention times, which form the basis of the analysis.

### Output

*   **Excel files (.xlsx):** The primary output of `O2OData` is a set of Excel files, one for each processed mzML file. Each output file provides a summary of the identified O2O clusters and their associated statistics. These summaries typically include:
    *   Information about whether a cluster passed the defined significance tests.
    *   Statistical measures for the m/z and RT of both unlabeled and labeled counterparts within each cluster, including averages, standard deviations, and confidence intervals.
    *   The calculated mass difference between paired signals within each cluster, which is crucial for validating the presence of heavy oxygen incorporation.
    *   The statistical significance of the observed mass differences, indicating the confidence level in classifying the identified signal pairs as true O2O pairs.

The `O2OData` function, through its structured workflow and reliance on other specialized functions, provides a comprehensive framework for analyzing HRMS data with the aim of identifying and characterizing O2O pairs, thereby revealing valuable information about heavy oxygen incorporation in various chemical and biological processes. 

