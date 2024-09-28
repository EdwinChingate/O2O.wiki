![](https://github.com/EdwinChingate/O2O/blob/main/Flowcharts/DarkFlowcharts/O2Omachine.svg)

The `O2Omachine` function is the core analytical engine of the workflow for identifying and characterizing O2O pairs in heavy oxygen-labeled HRMS data. It takes preprocessed signal data from the `O2OData` function and executes a sequence of operations to identify, group, and statistically analyze potential O2O pairs. This involves several steps: building an adjacency matrix to define relationships between signals, identifying cluster centroids, grouping signals into clusters based on their proximity to centroids, and finally summarizing the characteristics and statistical significance of each cluster.

### Workflow and Function Calls

1.  **Adjacency Matrix Generation**:
    *   [[AdjacencyMatGen]]: This function constructs an adjacency matrix that represents the relationships between signals based on their m/z and RT proximity. Signals are considered neighbors if their m/z and RT differences fall within specified tolerances (`max_mz_Tol`, `max_RT_Tol`). The resulting adjacency matrix is a binary matrix where a '1' indicates that two signals are neighbors and a '0' indicates that they are not.

2.  **Centroid Identification**:
    *   [[Centroids]]: This function identifies cluster centroids from the preprocessed signal data using the generated adjacency matrix. It employs a modified density-based clustering approach where signals with high intensities and multiple neighbors within the defined tolerances are prioritized as potential centroids. The number of centroids identified is limited by the `FeaturesNumber` parameter.

3.  **Kernel Construction**:
    *   [[RawKernel]]: This function calculates and compiles statistics for the identified centroids. These statistics, which include average m/z, average RT, standard deviations, and confidence intervals, form the basis for characterizing each cluster.

4.  **Signal Clustering**:
    *   [[ModulesK_Nearst]]: This function assigns each signal to its nearest centroid based on the calculated distances in the m/z and RT dimensions. This step groups signals into preliminary clusters centered around the previously identified centroids.

5.  **Cluster Summarization and Filtering**:
    *   [[SummaryClusters]]: This function performs a final analysis on each cluster, calculating statistics for each cluster, considering both light and heavy isotopes. It applies statistical tests to assess the significance of the observed mass differences between signals within a cluster, helping to confirm whether they represent true O2O pairs. Clusters that do not meet the specified criteria, such as having too few signals (`MinNumberCandidatesClustering`) or not exhibiting a statistically significant mass difference, are filtered out.

6.  **Output Generation**:
    *   The final output is written to an Excel file (.xlsx), providing a summary of the identified O2O clusters and their associated statistics.

### Parameters

*   [[min_mz`, `max_mz]]: Defines the m/z range for analysis.
*   [[minInt]]: Sets the minimum intensity threshold for signals to be considered.
*   [[MinSignalsSpectra]]: Specifies the minimum number of signals required in a spectrum.
*   [[ML]]:  Indicates the MS level for analysis.
*   [[MinDif`, `MaxDif]]: Define the mass difference range expected between unlabeled and labeled species.
*   [[min_RT`, `max_RT]]: Defines the retention time window for analysis.
*   [[max_mz_Tol]]: Defines the m/z tolerance for grouping signals during adjacency matrix construction.
*   [[max_RT_Tol]]: Sets the RT tolerance for grouping signals in the adjacency matrix.
*   [[FeaturesNumber]]:  Limits the number of O2O features identified.
*   [[MinSignals]]: Specifies the minimum number of signals required for a valid O2O cluster.
*   [[MinIntKernel]]: Sets the minimum intensity threshold for an O2O cluster.
*   [[alpha]]: Determines the significance level for statistical tests.
*   [[MaxDeep]]: Controls the depth of signal connection exploration during clustering.
*   [[SafetyFactor]]:  Influences the selection of potential cluster centroids.
*   [[TheoricalDif]]: Represents the theoretical mass difference between unlabeled and labeled species.
*   [[MinNumberCandidatesClustering]]:  Sets the minimum number of candidate signals for cluster analysis.

### Input Data

*   [[SignalsMat]]:  The `O2Omachine` function receives the preprocessed signal data as a NumPy array, `SignalsMat`. A NumPy array containing the preprocessed signal data, including m/z values, intensities, retention times, and other relevant information. Each row in the array represents a single signal.
*   [[DataSetName]]: The name of the dataset being processed. This name is used for the output file.

### Output

*   **Excel file (.xlsx)**: The function outputs its results to an Excel file (.xlsx) named using `DataSetName`. This file contains a summary of the identified and characterized O2O clusters and their associated statistics:
    *   **Pass**: A binary indicator (0 or 1) signifying whether the cluster passed the defined significance tests.
    *   **AverageRT\_1, StdRT\_1**: Average and standard deviation of retention times for unlabeled signals in the cluster.
    *   **AverageMZ\_1, StdMZ\_1**: Average and standard deviation of m/z values for unlabeled signals in the cluster.
    *   **l\_1**: The number of unlabeled signals in the cluster.
    *   **ConfidenceIntervalDa\_1, ConfidenceInterval\_1**: Confidence interval for the mass of unlabeled signals in Daltons and in ppm, respectively.
    *   **SumInt\_1**: Sum of intensities for unlabeled signals in the cluster.
    *   **AverageRT\_2, StdRT\_2**: Average and standard deviation of retention times for labeled signals in the cluster.
    *   **AverageMZ\_2, StdMZ\_2**:  Average and standard deviation of m/z values for labeled signals in the cluster.
    *   **l\_2**: The number of labeled signals in the cluster.
    *   **ConfidenceIntervalDa\_2, ConfidenceInterval\_2**: Confidence interval for the mass of labeled signals in Daltons and in ppm, respectively.
    *   **SumInt\_2**: Sum of intensities for labeled signals in the cluster.
    *   **Difference**: The calculated mass difference between paired signals within the cluster.
    *   **ConfidenceInterval**: Confidence interval for the mass difference.
    *   **ConfidenceInterval(ppm)\_dif**: Confidence interval for the mass difference in ppm.
    *   **ConfidenceInterval(ppm)\_mz1**:  Confidence interval for the m/z of unlabeled signals in ppm.
    *   **ConfidenceInterval(ppm)\_mz2**:  Confidence interval for the m/z of labeled signals in ppm.
    *   **tref**:  The critical value from the t-distribution used in statistical tests.
    *   **stMix**:  The pooled standard error used in statistical tests.


