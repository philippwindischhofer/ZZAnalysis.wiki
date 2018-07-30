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
3. create a new folder for the final training data and prepare the configuration file for it. Change the default configuration file as you see fit.
```
mkdir /path/to/training_data
cp ../example_campaign/settings_workdir.conf /path/to/training_data/settings.conf
./prepare_workdir.sh --source /path/to/MC_180218_prepared --dest /path/to/training_data/
```
4. create a new folder for the actual training campaign and start the training, using the list of previously determined input variables
```
mkdir /path/to/training_campaign
./run_distributed_training.sh /path/to/training_campaign/ --inputs ../example_campaign/example_inputs.conf
```