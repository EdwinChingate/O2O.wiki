The `JoinSpectra` function iterates through a mass spectrometry dataset, extracting the MS level and retention time for each spectrum.  The function then passes this information, along with several input parameters to the `SpectraSpectrum` function, which is responsible for further processing. 

### Workflow and Function Calls

1.  **spectrum.getMSLevel()**: This function is called within a loop iterating over each spectrum in the provided dataset. It retrieves the MS level of the current spectrum.
2.  **spectrum.getRT()**: This function is called after `spectrum.getMSLevel()`. It obtains the retention time of the current spectrum in seconds, which is immediately converted to minutes by dividing by 60. 
3.  [[SpectraSpectrum]]: This function is called for each spectrum in the dataset. It receives the MS level and the calculated retention time (in minutes) obtained from the preceding function calls, along with several parameters from the input. The output from this function call is then assigned to the `JoinedSpectra` variable.
4.  **gc.collect()**:  This function is called once after the loop iterating through the spectra has completed. It triggers garbage collection to reclaim unused memory.

### Functions calling JoinSpectra

* [[O2OData]]

### Parameters

*   [[DataSet]]: This parameter is expected to be a mass spectrometry dataset, most likely an iterable object containing data for each spectrum. 
*   [[min\_mz]]:  Minimum m/z value. Within the `JoinSpectra` function, this parameter is passed to the `SpectraSpectrum` function. 
*   [[max\_mz]]: Maximum m/z value. Like `min_mz`, this parameter is passed to the `SpectraSpectrum` function.
*   [[minInt]]: Minimum intensity value. This parameter is provided as an input to the `SpectraSpectrum` function. 
*   [[ML]]: Target MS level. This value is passed to the `SpectraSpectrum` function.
*   [[MinDif]]: Minimum m/z difference. This parameter is passed to the `SpectraSpectrum` function.
*   [[MaxDif]]: Maximum m/z difference. This parameter is provided to the `SpectraSpectrum` function.
*   [[min\_RT]]: Minimum retention time. This value is given as an input to the `SpectraSpectrum` function.
*   [[max\_RT]]: Maximum retention time. This parameter is passed to the `SpectraSpectrum` function.

### Input

*   [[DataSet]]:  A mass spectrometry dataset.

### Output

*   [[JoinedSpectra]]:  The `JoinedSpectra` variable is assigned the output received from the `SpectraSpectrum` function. A NumPy array containing information about potential isotopic pairs.

