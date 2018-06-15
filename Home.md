These pages contain a somewhat technical documentation of a Bayesian approach to event categorization, and how it integrates itself into the present analysis workflow.

See [here] for a self-contained report about the subject, focusing more on the theoretical aspects rather than the actual implementation. If you want to reproduce, use and / or extend the current framework, clone this repository and check out the "experimental" branch.

A complete training and evaluation campaign consists of the following steps:

1. determination of the input variables that are used and definition of the event categories
2. preparation of the training, validation and test data
3. training an ensemble of neural networks for the computation of likelihood ratios
4. evaluating the trained networks on the complete dataset
5. determination of the category priors
6. performance evaluation