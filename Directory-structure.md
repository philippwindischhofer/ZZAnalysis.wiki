To follow these steps, you should have at your disposal a complete set of CJLST NTuples, comprising both signal and background MC, as well as data (from which only the control region will be needed). Signal samples will be needed for several Higgs mass points. In addition, sample with Pythia scale variations (`*_tuneup, *_tunedown`) are required as part of the evaluation of systematic uncertainties. 

The directory structure will usually look like
* `MC_ROOT`
  * `AllData`
    * `ZZ4lAnalysis.root`
  * `VBFH125`
    * `ZZ4lAnalysis.root`
  * `[...]`

That is, each data sample is contained in a separate file. This will form the input dataset needed for all following steps.