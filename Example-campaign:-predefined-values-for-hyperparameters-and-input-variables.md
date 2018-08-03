All plots and results in the official project report were produced starting from the MC campaign of February 18th, 2018. Let the raw files of this production campaign be contained in `MC_180218`.

0. `cd` to the folder holding all the shell scripts
```
cd ZZAnalysis/AnalysisStep/test/Control
```

1. create a new folder for the randomized samples:
```
mkdir /path/to/MC_180218_prepared/
```
2. randomize the samples and add the additionally needed input variables
```
./prepare_data.sh --source /path/to/MC_180218/ --dest /path/to/MC_180218_prepared
```
3. generate additional files that contain the variations for the determination of systematic uncertainties
```
./prepare_systematics.sh /path/to/MC_180218_prepared
```
4. create a new folder for the final training data and prepare the configuration file for it. Change the default configuration file as you see fit.
```
mkdir /path/to/training_data
cp ../example_campaign/settings_workdir.conf /path/to/training_data/settings.conf
./prepare_workdir.sh --source /path/to/MC_180218_prepared --dest /path/to/training_data/
```
5. prepare the reference values for the classification performance achieved by the currently used "greedy" algorithm ($LUMI is the integrated luminosity in fb^-1 for the reference)
```
./make_legacy_references.sh --dest /path/to/reference/ --source /path/to/training_data/ --lumi $LUMI
```
6. create a new folder for the actual training campaign and start the training, using already predetermined values for the hyperparameters and the input variables
```
mkdir /path/to/training_campaign
./run_distributed_training.sh /path/to/training_campaign/ --workdir /path/to/training_data/ --inputs ../example_campaign/example_inputs.conf --hyperpars ../example_campaign/example_hyperparameters.conf
```
7. apply the fully trained networks to the MC files
```
./run_distributed_augmentation_all.sh /path/to/training_campaign/ --workdir /path/to/training_data/
```
8. calibrate the discriminants (i.e. estimate the distributions of the neural network outputs)
```
./run_distributed_calibration.sh /path/to/training_campaign/ --workdir /path/to/training_data/
```
9. determine the category priors
```
./run_distributed_bayesian_prior_optimization.sh /path/to/training_campaign/ --engine $ENGINE --ref /path/to/reference/
```
10. generate the plots for the category signal composition (if needed)
```
./run_distributed_benchmarking_with_priors_allmasspoints.sh /path/to/training_campaign/ --engine $ENGINE --ref /path/to/reference/ --priors priors_bkg.txt
```
11. generate the migration matrix (compares the currently used and Bayesian classification schemes)
```
./run_migration_matrix_plotting.sh /path/to/training_campaign/run/ --engine $ENGINE
```
This completes the setting up of the Bayesian classifier and it is now ready to be used within the CJLST HZZ analysis. The steps below explain how one continues to produce analysis results, using the new classification.

12. perform the parameterization of the yields:
```
./run_yields.sh /path/to/training_campaign/run/ --engine $ENGINE
```
This will create a folder `yield_parameterization_$ENGINE` in the campaign directory, containing the fits and parameterizations of the yields.

13. assess the systematic uncertainties:
```
./run_systematics.sh /path/to/training_campaign/run/ --engine $ENGINE
```
This will create a folder `systematic_undertainties_$ENGINE` in the campaign directory, containing the needed files.

14. use the produced files as input to the Higgs combination tool, following the steps described [here](https://gitlab.cern.ch/HZZ4l/Datacards13TeV/wikis/home)
