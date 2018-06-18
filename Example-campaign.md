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
sh prepare_data.sh /path/to/MC_180218 /path/to/MC_180218_prepared
```
3. generate additional files that contain the variations for the determination of systematic uncertainties
```
python ../Python/prepare_systematics.py /path/to/MC_180218_prepared
```
4. create a new folder for the final training data and prepare the configuration file for it. Change the default configuration file as you see fit.
```
mkdir /path/to/training_data
cp ../example_campaign/settings_workdir.conf /path/to/training_data
python ../prepare_workdir.py /path/to/training_data
```
5. prepare the reference values for the classification performance achieved by the currently used "greedy" algorithm
```
./make_legacy_references.sh /path/to/reference $LUMI
```
6. create a new folder for the actual training campaign and start the training, using already predetermined values for the hyperparameters and the input variables
```
mkdir /path/to/campaign
./run_distributed_training.sh /path/to/campaign ../example_campaign/example_inputs.conf ../example_campaign/example_hyperparameters.conf
```
7. apply the fully trained networks to the MC files
```
./run_distributed_augmentation_all.sh /path/to/campaign
```
8. determine the category priors
```
./run_distributed_bayesian_prior_optimization.sh /path/to/campaign $ENGINE
```
9. package the classifier and prepare it to be used by the rest of the analysis chain
```
./package_classifier.sh /path/to/campaign/run /path/to/packaged_classifier $ENGINE
```
10. set the correct `/path/to/packaged_classifier` in `run_yields.cpp` and `run_systematics.cpp`, re-build their executables and run them
```
/path/to/run_yields
/path/to/run_systematics | example_systematics.txt
```
11. convert the raw output of `run_systematics` into the YAML format needed by `combine`, namely `systematics_expt_13TeV.yaml` and `systematics_theory_13TeV.yaml`.
```
python ../Systematics2YAML.py /path/to/example_systematics.txt /output_path
```
12. produce the signal composition plots for all the categories
```
./run_distributed_benchmarking_with_priors_allmasspoints.sh /path/to/campaign $ENGINE priors_bkg.txt
```