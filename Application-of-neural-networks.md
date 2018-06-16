Once the training is complete (depending on the complexity of the model and the number of input parameters, this can take 12-24 hours), the next step is to take the fully trained networks and to evaluate them on the events contained in the training, validation and test datasets. The computed values will form the input to the actual event classification algorithm.

* This "augmentation" step is controlled by [run_distributed_augmentation_all.sh](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Control/run_distributed_augmentation_all.sh). Run it as `sh run_distributed_augmentation_all.sh TRAINING_ROOT`. This will take the chunked files in `WORKDIR_ROOT` (at the moment, the directory path is still hard-coded inside this script) and launch a separate batch job for each file.

Once all jobs are completed, `TRAINING_ROOT` will now also contain the augmented, still chunked, MC files:
* `TRAINING_ROOT`
    - `campaign.conf`
    - `bin/`
    - `RUN1/`
        - `settings.conf`
        - `training/`
        - `settings_training/`
        - `augmentation_training_chunks`
        - `augmentation_validation_chunks`
        - `augmentation_test_chunks`
        - `settings_augmentation_training_chunks`
        - `settings_augmentation_validation_chunks`
        - `settings_augmentation_test_chunks`
