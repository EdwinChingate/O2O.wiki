## JoinSpectra Function Documentation

### Brief Explanation:

The `JoinSpectra` function iterates through a dataset of mass spectra, extracting information about potential isotopic pairs based on user-defined criteria, and compiles this data into a structured format. This process is essential for analyzing heavy oxygen (O18) labeling experiments, where the mass shift caused by the heavier O18 isotope helps identify isotopic pairs.

### Workflow and Function Calls

1.  **Initialization:**
    *   **`FirstSpectrum = True`:**  Sets a global variable to `True`, signaling that the first spectrum in the dataset is being processed. This is used by the `JoiningSpectrum` function.
    *   **`c = 0`:** Initializes a counter variable, `c`, to keep track of the spectra being processed.
    *   **`JoinedSpectra = []`:**  Creates an empty list called `JoinedSpectra`, which will ultimately store information about potential isotopic pairs.

2.  **Iterating Through Spectra:**
    *   The function loops through each `spectrum` in the input `DataSet`.

3.  **Spectrum-Level Processing:**
    *   **Extract Metadata:**  For each `spectrum`, the function extracts its MS level (`MSLevel`) and retention time (`RT`). The `RT` is then converted from seconds to minutes.
    *   **Call `SpectraSpectrum`:** The function calls the `SpectraSpectrum` function, passing the `MSLevel`, `RT`, along with other parameters. The `SpectraSpectrum` function is responsible for processing the spectrum data based on the provided parameters and criteria, including m/z ranges, intensity thresholds, and mass differences related to O18 labeling. This function returns a modified `JoinedSpectra` list containing the extracted isotopic pair information.
    *   **Increment Counter:** The spectrum counter `c` is incremented after processing each spectrum.

4.  **Clean Up:**
    *   The function uses `del` to delete the `RT`, `MSLevel`, `c`, and `FirstSpectrum` variables.  The garbage collector (`gc.collect()`) is also called. These steps are likely performed to free up memory after processing each spectrum.
5.  **Return:**
    *   After processing all spectra in the `DataSet`, the function returns the `JoinedSpectra` list. This list likely contains information about potential isotopic pairs, extracted from the spectra meeting the defined criteria.

### Functions calling JoinSpectra

*   **`O2OData`:**  This function uses `JoinSpectra` to process the input mass spectrometry dataset. The output of `JoinSpectra` is stored in the `SignalsMat` variable for further analysis.

### Parameters

*   **`DataSet`:** The input mass spectrometry data.  The format should be compatible with the `pyopenms` library, allowing for the extraction of spectral information.
*   **`min_mz` (default = 200):**  The minimum m/z value for signals to be considered in the isotopic pair analysis.  This parameter defines the lower bound of the m/z range of interest.
*   **`max_mz` (default = 300):**  The maximum m/z value considered, defining the upper bound of the m/z range.
*   **`minInt` (default = 1e2):** The minimum intensity threshold for considering a signal within a spectrum. Signals below this threshold are disregarded.
*   **`ML` (default = 1):**  Specifies the MS level for analysis. The function only processes spectra with this MS level.
*   **`MinDif` (default = 2.0038):** The minimum m/z difference between two signals within a spectrum to be considered as a potential isotopic pair. This value relates to the expected mass shift due to the O18 isotope.
*   **`MaxDif` (default = 2.0046):** The maximum m/z difference allowed for a pair of signals to be considered a potential isotopic pair, setting an upper limit on the mass shift attributed to O18 labeling.
*   **`min_RT` (default = 0):**  The minimum retention time (in minutes) for considering a spectrum.  Spectra with retention times below this value are filtered out.
*   **`max_RT` (default = 100):**  The maximum retention time (in minutes) considered for the analysis. Spectra exceeding this retention time are not processed.

### Input

*   **`DataSet`:**  The input mass spectrometry dataset, likely in a format compatible with the `pyopenms` library. This dataset contains multiple spectra, each with its own set of signals characterized by m/z values, intensities, and retention times.
*   **Spectrum Data:**  Within the loop, the function accesses data associated with each `spectrum`, including:
    *   **`MSLevel`:**  The MS level of the specific spectrum.
    *   **`RT`:**  The retention time of the spectrum (originally in seconds but converted to minutes).

### Output

*   **`JoinedSpectra`:** A list containing processed data, likely in a structured format. While the precise structure isn't explicitly defined within the provided `JoinSpectra` code, it likely includes information about the potential isotopic pairs identified within each spectrum. This information might involve m/z values of the pairs, their corresponding intensities, and the retention time of the spectrum they were found in. The `JoinedSpectra` list is likely further analyzed by other functions to identify and characterize isotopic clusters related to O18 labeling. 

**Important Note:**  The documentation provided here solely describes the internal operations of the `JoinSpectra` function, based on the provided source code. The specific data structures and operations within functions called by `JoinSpectra`, such as `SpectraSpectrum`, are not detailed here.  


### Updated Documentation for `JoinSpectra`

#### Brief Explanation
The `JoinSpectra` function processes mass spectrometry data to find potential isotopic pairs in each spectrum, which is especially helpful for analyzing heavy oxygen (O18) labeling. It filters spectra and peaks based on criteria defined by the input parameters, calculates mass differences between peaks, and puts together the processed data, including retention times and a spectrum counter.

#### Workflow and Function Calls

1.  **Initialization**: The function initializes variables:
    *   `FirstSpectrum` is set to `True`, indicating the start of the spectral processing.
    *   `c`, the spectrum counter, is initialized to 0.
    *   An empty list `JoinedSpectra` is created to store processed spectral data.
2.  **Iterate through Spectra**: The function iterates through each `spectrum` in the input `DataSet` using a `for` loop:
    ```python
    for spectrum in DataSet:
        # Code to process each spectrum 
    ```
3.  **Extract MS Level and Retention Time**: Inside the loop, it extracts the MS level (`MSLevel`) and retention time (`RT`) for each `spectrum`. The `RT` is converted to minutes.
4.  **Call `SpectraSpectrum` Function:** The function calls `SpectraSpectrum`, passing `MSLevel`, `RT`, and several input parameters (`min_RT`, `max_RT`, `ML`, `c`, `min_mz`, `max_mz`, `minInt`, `JoinedSpectra`, and `spectrum`). This function performs filtering and processing steps based on these parameters.
5.  **Update Counter and Iterate**: The spectrum counter `c` is incremented, and the loop continues to the next spectrum in the `DataSet`.
6.  **Cleanup**: After processing all spectra, temporary variables (`c` and `FirstSpectrum`) are deleted, and the garbage collector (`gc.collect()`) is called to free up memory.
7.  **Return `JoinedSpectra`**: The function returns the `JoinedSpectra` data structure containing the processed spectral data.

#### Functions calling `JoinSpectra`

*   `O2OData`: This function calls `JoinSpectra` to process the mass spectrometry data.

#### Parameters

*   **`DataSet`**: The input mass spectrometry data, likely in mzML format.
*   **`min_mz`**: Minimum m/z value for filtering peaks in a spectrum.
*   **`max_mz`**: Maximum m/z value for filtering peaks in a spectrum.
*   **`minInt`**: Minimum intensity value for filtering peaks in a spectrum.
*   **`ML`**: Target MS level for analysis (e.g., MS1 or MS2).
*   **`MinDif`**: Minimum m/z difference for identifying potential isotopic pairs. This parameter is related to the expected mass shifts due to heavy oxygen (O18) labeling.
*   **`MaxDif`**: Maximum m/z difference for identifying potential isotopic pairs. Like `MinDif`, this parameter is involved in filtering or identifying isotopic pairs based on mass differences.
*   **`min_RT`**: Minimum retention time for filtering spectra.
*   **`max_RT`**: Maximum retention time for filtering spectra.

#### Input

*   The function takes mass spectrometry data in mzML format, stored in a folder specified by the user. 
*   The function uses multiple parameters to filter and process the data.

#### Output

*   The function outputs a data structure called `JoinedSpectra`. While its specific structure is not explicitly defined in the provided source code excerpts, it likely contains information about potential isotopic pairs, incorporating retention times and a spectrum counter. 




