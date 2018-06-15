The first choice to be made is the definition of event categories. That is, each category must be assigned a name and a collection of events whose characteristics will _implicitly_ define the (intended composition of) the individual categories.

The current setup uses a total of 11 categories that are used internally by the classification algorithm: `ZHMET`, `ZHh`, `ZHl`, `WHh`, `WHl`, `VBF`, `ttHh`, `ttHl`, `ggH`, `ZX`, `qq`. `ZX` and `qq` target the two dominant background sources coming from `Z+X` and `qq -> ZZ`.

In Bayesian classification, the likelihood ratio for all possible pairs of categories is computed. This computation can be based on a different set of event variables for every pair. These features can either be selected manually, or in an automatized way. The latter option trains a BDT to discriminate between events from a given pair, and selects as input variables those with the highest ranking in terms of their `fscore`, i.e. the number of times that this feature was used to implement a cut in the ensemble of trees.

* the automated selection is handled by [this Python script](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Python/input_feature_selection.py). It should be called as `python input_feature_selection.py output_file_name MELA_y_n threshold`. `output_file_name` names a configuration file that will contain the selected variables for each neural network, `MELA_y_n` must either be passed as `y` or `n`, corresponding to whether or not MELA variables should also be used as inputs. Finally, `threshold` controls the selectivity: a value of 1.0 would accept any variable that is used at least once by the trained BDT, a value of 0.0 would not accept _any_ variable. Meaningful values are usually in the range 0.8-0.99.

* Internally, the variables are first ranked in order of decreasing `fscore` as assigned by the trained BDT. The score values are then normalized such that they sum to one. Starting from the top of this list, input features are selected as long as their cumulative `fscore` remains below `threshold`.

* The generated configuration file is written in the [INI format](https://en.wikipedia.org/wiki/INI_file) and contains a separate section for each category pair. The name of each section corresponds to the identifier of the neural network that will ultimately be used to compute the likelihood ratio for the corresponding pair. The name of the network is derived from the names of the two categories that are associated to it: for the pair `(catA, catB)`, the identifier of the neural network would be `D_catA_catB_ML`. 
Each section in the configuration file will have the following structure: 
```
[D_catA_catB_ML]
nonperiodic_columns = var1; var2; [...]
periodic_columns = var3; var4; [...]
```
* The separation into nonperiodic (all variables except angles) and periodic variables (all angles) is necessary to ensure a proper encoding of the latter. Any periodic angle `var` that is used as input to the neural network is not passed directly, but encoded as the tuple `(sin(var), cos(var))`, which preserves the wrap-around at 2pi.
* If you do not want to use the automatic selection, just create a new config file and fill it in the format above. Of course, one can also manually edit the configuration file generated through the BDT-based approach to fine-tune the variable selection.
* 



input parameter determination via BDTs, default selection, define event categories in the automated creation of the neural networks