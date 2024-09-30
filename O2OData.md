The `O2OData` function iterates through mass spectrometry datasets present within a specified folder and, if the datasets meet certain criteria, subjects them to analysis by the `O2Omachine` function. 

### Workflow and Function Calls

1.  **Define Data Folder Path:** The function first constructs the path to the folder containing the mass spectrometry datasets using the input `Folder` variable and string concatenation. This path is stored in the `DataFolder` variable.
2.  **Iterate through Datasets:** The `O2OData` function then enters a loop, iterating through each file name within the `DataFolder` directory using `os.listdir()`.
3.  **Print Dataset Name:** Inside the loop, the function prints the name of the current dataset using the `print` function.
4.  **Load Dataset:** The [[ChargeDataSet]] function is called to load the data from the current dataset file into a `DataSet` object.
5.  **Process Dataset with 'JoinSpectra':** The function calls [[JoinSpectra]], passing the loaded `DataSet` and several input parameters. This function returns a result, which is stored in the `SignalsMat` variable.
6.  **Reset DataSet Object:** The `reset()` method is called on the `DataSet` object, likely to clear its contents and prepare it for potential reuse or deallocation.
7.  **Conditional Analysis with 'O2Omachine':** The function checks if the length of `SignalsMat` (obtained from `JoinSpectra`) exceeds the value specified by the `MinSignalsSpectra` parameter. If this condition is met, the [[O2Omachine]] function is called with the dataset name (`DataSetName`) and `SignalsMat`, along with other input parameters.
8.  **Cleanup:** The `del SignalsMat` statement removes the `SignalsMat` variable, followed by a call to `gc.collect()` to trigger garbage collection and reclaim unused memory. This cleanup process aims to manage memory usage, especially when handling large datasets.


### Parameters

*   [[Folder]]: A string specifying the name of the folder that contains the mass spectrometry datasets to be processed. Defaults to 'Data'.
*   [[min\_mz]]: Minimum m/z value. This parameter is passed directly to the `JoinSpectra` and `O2Omachine` functions.
*   [[max\_mz]]: Maximum m/z value, also passed directly to `JoinSpectra` and `O2Omachine`.
*   [[minInt]]: Minimum intensity value. This parameter is passed as an input to both the `JoinSpectra` and `O2Omachine` functions.
*   [[MinSignalsSpectra]]: This parameter, used in a conditional statement, likely sets a threshold for the minimum number of signals required in a spectrum for further processing with `O2Omachine`.
*   [[ML]]: This parameter, passed to both `JoinSpectra` and `O2Omachine`, likely represents a target MS level used in data processing.
*   [[MinDif]]: Minimum m/z difference, provided as an input to both `JoinSpectra` and `O2Omachine`.  This parameter is related to the expected mass shifts due to isotopic labeling.
*   [[MaxDif]]: Maximum m/z difference. Like `MinDif`, this parameter is passed to `JoinSpectra` and `O2Omachine` and is involved in filtering or identifying isotopic pairs based on mass differences.
*   [[min\_RT]]: Minimum retention time, passed as an input to `JoinSpectra` and `O2Omachine`.
*   [[max\_RT]]: Maximum retention time. Similar to `min_RT`, this parameter is provided to `JoinSpectra` and `O2Omachine`.
*   [[max\_mz\_Tol]]: Maximum m/z tolerance. This parameter is passed as an input to the `O2Omachine` function.
*   [[max\_RT\_Tol]]: Maximum retention time tolerance, provided as an input to the `O2Omachine` function.
*   [[FeaturesNumber]]: This parameter, passed to `O2Omachine`; it is the number of features or peaks to be considered or extracted during data analysis.
*   [[MinSignals]]: Minimum number of signals, passed to `O2Omachine`.
*   [[MinIntKernel]]: Minimum intensity for kernel. This parameter is provided as input to the `O2Omachine` function and relate to a threshold used in a kernel density estimation or a related algorithm.
*   [[alpha]]: Alpha value. This parameter, associated with statistical significance, is passed as input to the `O2Omachine` function.
*   [[MaxDeep]]: Maximum depth. This parameter is provided as input to the `O2Omachine` function and relate to the depth of a search algorithm or a recursive process.
*   [[SafetyFactor]]: Safety factor, passed to `O2Omachine`. 
*   [[TheoricalDif]]: Theoretical difference. This parameter, provided as input to `O2Omachine`, represents a theoretical mass difference, related to the mass shift induced by heavy oxygen (O18) labeling.
*   [[MinNumberCandidatesClustering]]: Minimum number of candidates for clustering. This parameter is passed to the `O2Omachine` function and is used as a threshold to determine if a cluster of signals is substantial enough for further analysis.

### Input

*   [[Folder]]: it is the folder name containing mass spectrometry datasets in mzML format as input.


