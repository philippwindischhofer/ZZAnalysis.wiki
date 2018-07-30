With the neural networks trained and their output appended to the trees, the next step will be to "calibrate" them, i.e. to estimate the probability distributions whose ratios will approximate - numerically - the likelihood ratio.

* This step is handled by [run_distributed_calibration.sh](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Control/run_distributed_calibration.sh). It is started in a similar manner, by doing `./run_distributed_calibration.sh /path/to/training_campaign/ --workdir /path/to/training_data/`. First, this will `hadd` together all augmented chunks corresponding to a single MC file.
* Then, for each network, it will fill histograms of the neural network's output on the training, validation and test datasets. (Note: the histograms based on the test dataset were used only during the development phase for cross-checks. They are not used in any way for the actual classification.)
* This output will be stored in the folders `calibration_training`, `calibration_validation` and `calibration_test` that will be created in the run directory. They will contain `*.root` files that store the histograms (and an interpolated version thereof) themselves, as well as their plots as `*.pdf` files.

The directory tree will thus look as follows:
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