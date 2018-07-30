After the calibration, the classification algorithm can, in principle, already be applied to the events in the test dataset. To fine-tune its performance, however, the category priors should be chosen appropriately. This is done through Bayesian optimization in such a way that the [Punzi purity](https://arxiv.org/abs/physics/0308063) of each category attains a maximum. The validation dataset will be used for this step.

* the prior optimization is mainly handled by [SequentialBayesianPriorOptimizer.py](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Python/SequentialBayesianPriorOptimizer.py). The controlling shell script is [run_distributed_bayesian_prior_optimization.sh](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Control/run_distributed_bayesian_prior_optimization.sh). The optimization of the priors is launched for a specific training campaign by `./run_distributed_bayesian_prior_optimization.sh /path/to/training_campaign --engine $ENGINE_NAME --ref $REF_DIR` Here, `ENGINE_NAME` identifies the algorithm that should be used to combine the individual likelihood ratios into the category that best matches the event. Currently, two different algorithms are recommended: `robin` implements a round-robin tournament to determine the "winner", while `tree` uses a single-elimination tournament for the same purpose. Both methods achieve very similar performance. `$REF_DIR` holds a number of reference files. See [the full outline](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Example-campaign:-predefined-values-for-hyperparameters-and-input-variables) for how it is created.

This step is very time-consuming, owing to the intrinsic sequential nature of the task (24-48h). It will extend the run directory tree as follows:

* `TRAINING_ROOT`
    - `campaign.conf`
    - `bin/`
    - `RUN1/`
        - `settings.conf`
        - `training/`
        - `settings_training/`
        - `augmentation_training_chunks/`
        - `augmentation_validation_chunks/`
        - `augmentation_test_chunks/`
        - `settings_augmentation_training_chunks/`
        - `settings_augmentation_validation_chunks/`
        - `settings_augmentation_test_chunks/`
        - `calibration_training/`
        - `calibration_validation/`
        - `calibration_test/`
        - `settings_calibration/`
        - `priors_ENGINE/`
        - `settings_priors_ENGINE/`

The directory `priors_ENGINE` will contain all the necessary output files that specify the priors for each category, `settings_priors_ENGINE` will hold the logging output etc.