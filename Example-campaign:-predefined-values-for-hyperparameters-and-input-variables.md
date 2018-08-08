All plots and results in the official project report were produced starting from the MC campaign of February 18th, 2018. Let the raw files of this production campaign be contained in `MC_DIR=MC_180218`. Going through the full training campaign involves several directories. To reduce the amount of typing required, the default directories can be stored in environment variables (set in `set_paths.sh`, see step 0 below). If these variables are set, the parameters indicated in the scripts below become optional, but can be used to override the default choice.

0. `cd` to the folder holding all the shell scripts and source the environment variables (update them to correspond to your directory structure)
```
cd ZZAnalysis/AnalysisStep/test/Control
source set_paths.sh
```

1. create a new folder for the randomized samples:
```
mkdir $MC_PREPARED_DIR
```
2. randomize the samples and add the additionally needed input variables
```
./prepare_data.sh --source $MC_DIR --dest $MC_PREPARED_DIR
```
3. generate additional files that contain the variations for the determination of systematic uncertainties
```
./prepare_systematics.sh $MC_PREPARED_DIR
```
4. create a new folder for the final training data and prepare the configuration file for it. Change the default configuration file as you see fit.
```
mkdir $MC_TRAINING_DIR
cp ../example_campaign/settings_workdir.conf $MC_TRAINING_DIR/settings.conf
./prepare_workdir.sh --source $MC_PREPARED_DIR --dest $MC_TRAINING_DIR
```
5. prepare the reference values for the classification performance achieved by the currently used "greedy" algorithm ($LUMI is the integrated luminosity in fb^-1 for the reference)
```
./make_legacy_references.sh --dest $LEGACY_REF_DIR --source $MC_TRAINING_DIR --lumi $LUMI
```
6. create a new folder for the actual training campaign and start the training, using already predetermined values for the hyperparameters and the input variables
```
mkdir $CAMPAIGN_DIR
./run_distributed_training.sh $CAMPAIGN_DIR --workdir $MC_TRAINING_DIR --inputs ../example_campaign/example_inputs.conf --hyperpars ../example_campaign/example_hyperparameters.conf
```
7. apply the fully trained networks to the MC files
```
./run_distributed_augmentation_all.sh $CAMPAIGN_DIR --workdir $MC_TRAINING_DIR
```
8. calibrate the discriminants (i.e. estimate the distributions of the neural network outputs)
```
./run_distributed_calibration.sh $CAMPAIGN_DIR --workdir $MC_TRAINING_DIR
```
9. determine the category priors
```
./run_distributed_bayesian_prior_optimization.sh $CAMPAIGN_DIR --engine $ENGINE --ref $LEGACY_REF_DIR --lumi $LUMI
```
10. generate the plots for the category signal composition (if needed)
```
./run_distributed_benchmarking_with_priors_allmasspoints.sh $CAMPAIGN_DIR --engine $ENGINE --ref $LEGACY_REF_DIR 
 --lumi $LUMI
```
11. generate the migration matrix (compares the currently used and Bayesian classification schemes)
```
./run_migration_matrix_plotting.sh $CAMPAIGN_DIR --engine $ENGINE
```
This completes the setting up of the Bayesian classifier and it is now ready to be used within the CJLST HZZ analysis. The steps below explain how one continues to produce analysis results, using the new classification.

12. perform the parameterization of the yields:
```
./run_yields.sh $CAMPAIGN_DIR --engine $ENGINE --lumi $LUMI
```
This will create a folder `yield_parameterization_$ENGINE` in the campaign directory, containing the fits and parameterizations of the yields.

13. assess the systematic uncertainties:
```
./run_systematics.sh $CAMPAIGN_DIR --engine $ENGINE
```
This will create a folder `systematic_uncertainties_$ENGINE` in the campaign directory, containing the needed files.

14. use the produced files as input to the Higgs combination tool, following the steps described [here](https://gitlab.cern.ch/HZZ4l/Datacards13TeV/wikis/home)
