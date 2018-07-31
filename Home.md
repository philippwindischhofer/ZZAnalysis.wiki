These pages contain a somewhat technical documentation of a Bayesian approach to event categorization, and how it integrates itself into the present analysis workflow.

See [here](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/documentation.pdf) for a self-contained report about the subject, focusing more on the theoretical aspects rather than the actual implementation. 

_See the [readme](https://github.com/philippwindischhofer/ZZAnalysis) file for installation instructions._

Here are a couple of step-by-step tutorials, covering different situations:
1. [example campaign: selecting the input variables](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Example-campaign:-input-variable-selection)
2. [example campaign: determining the optimal hyperparameters to be used](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Example-campaign:-hyperparameter-sweep)
3. [example campaign: training with a fixed collection of input variables and network hyperparameters](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Example-campaign:-predefined-values-for-hyperparameters-and-input-variables)

More in-depth information about the steps that are important are found on the following pages:

0. [preparation of the directory structure](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Directory-structure)
1. [selection of input variables](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Input-variables) and [ definition of event categories](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Event-categories)
2. [preparation of the training, validation and test data](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Preparation-of-the-datasets)
3. [training an ensemble of neural networks for the computation of likelihood ratios](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Training)
4. [evaluating the trained networks on the complete dataset](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Application-of-neural-networks)
5. [calibration of the neural network output](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Calibration)
6. [determination of the category priors](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Determination-of-category-priors)
7. [performance evaluation](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Performance-evaluation)

See the following pages for an overview of the central code pieces:
1. [control flow](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Control-flow)
2. [Python: training, application of the trained ensemble, determination of category priors](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Python-codebase)
3. [C++: performance evaluation](https://github.com/philippwindischhofer/ZZAnalysis/wiki/C---codebase)

PS: many of the above steps assume access to a batch system. The controlling scripts were developed for and used with the T3 cluster at LLR, which uses HTCondor. If you use this code elsewhere, you will need to adjust the path to the job submitter.