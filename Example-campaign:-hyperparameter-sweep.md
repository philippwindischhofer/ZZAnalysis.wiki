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
4. create a new folder for the actual training campaign and prepare the configuration file, determining how the individual hyperparameters are going to be scanned.
```
mkdir /path/to/training_campaign
cp ../example_campaign/hyperparam_sweep_campaign.conf /path/to/training_campaign/campaign.conf
```
As an example, `campaign.conf` could look like the following:
```
[global]
# defines the type of neural network to be used
model_type = SimpleModel

# any section name starting with '!' defines a new sweep direction
# the 'variables' (can be a list) then determine the parameters affected by this sweep, defined further below
[!neurons_sweep]
variables = number_neurons

[!layer_sweep]
variables = number_layers

# this is a variable that modifies the hyperparameters of the networks
[number_neurons]
# '[all:' indicates that this should affect *all* neural networks equally, alternatively, the name of a single model can be specified here
variable = [all:hyperparameters
behaviour = append
# this describes the actual range of the sweep, *excluding* the end (i.e. the exact same behavior as np.arange)
start = number_neurons: 48
end = number_neurons: 80
step = number_neurons: 16

[number_layers]
variable = [all:hyperparameters
behaviour = append
start = number_layers: 4
end = number_layers: 5
step = number_layers: 1
```

Then start the training, using the list of previously determined input variables
```
./run_distributed_training.sh /path/to/training_campaign/ --inputs ../example_campaign/example_inputs.conf
```

This will create a number of run directories, one for each combination of hyperparameters.

5. Once all the training jobs have been completed, the script `ZZAnalysis/AnalysisStep/test/Python/ModelCombiner.py` needs to be run. It allows to take the trained models with different hyperparameters and to keep only the best of each, also generating a configuration file for the hyperparameter settings.
Run it as follows:
```
python ZZAnalysis/AnalysisStep/test/Python/ModelCombiner.py /path/to/training_campaign /path/to/output_campaign
```
where `output_campaign` is the path to where the models with optimized hyperparameters should be placed.

In case the hyperparameter sweep involves more than a single training campaign, multiple directories can be passed to `ModelCombiner`:
```
python ZZAnalysis/AnalysisStep/test/Python/ModelCombiner.py /path/to/training_campaign_1 [...] /path/to/training_campaign_n /path/to/output_campaign
```