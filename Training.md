The training, validation and part of the performance evaluation steps will make use of a separate directory tree. For the start of a new training campaign, create a new, empty directory `TRAINING_ROOT`.
* The training process will be handled by [run_distributed_training.sh](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Control/run_distributed_training.sh), whose job it is to prepare and launch batch jobs, one for each neural network.
* `run_distributed_training.sh` accepts different parameters:
   - if you can already specify the hyperparameters of each network, place your choices in a configuration file `hyperparameters.conf`. The format follows that of the input variable selection, i.e. the config file will contain a separate section for each neural network. Then, just run `./run_distributed_training.sh TRAINING_ROOT --workdir /path/to/training_data/ --input /path/to/input_variables.conf --hyperpars /path/to/hyperparameters.conf`, where `input_variables.conf` holds your selection of input variables for each neural network.
The following shows an example for `hyperparameters.conf`:
```
[...]
[D_VBF_WHh_ML]
hyperparameters = number_layers: 2.0, number_neurons: 48.0
[...]
```
   - if the configuration file `TRAINING_ROOT/campaign.conf` exists, it will be read. It is used to specify the hyperparameters of the networks, and to perform sweeps of these hyperparameters. For example, the following will train a complete set of neural networks for every possible combination of hidden layers and hidden neurons that lie in the specified ranges (see below for an example). The training for every combination of hyperparameters will be contained in a separate folder. In this case, the configuration file with a specific choice of hyperparameters need not be provided and the training is started by `./run_distributed_training.sh TRAINING_ROOT --workdir /path/to/training_data/ --inputs /path/to/input_variables.conf`.
The following is an example for `campaign.conf`, to be used to sweep `number_layers` from 1 to 4 and `number_neurons` from 48 to 64 in steps of 16.
```
[global]
model_type = SimpleModel

[!neurons_sweep]
variables = number_neurons

[!layer_sweep]
variables = number_layers

[number_neurons]
variable = [all:hyperparameters
behaviour = append
start = number_neurons: 48
end = number_neurons: 80
step = number_neurons: 16

[number_layers]
variable = [all:hyperparameters
behaviour = append
start = number_layers: 0
end = number_layers: 4
step = number_layers: 1
```

The resulting directory tree for a training campaign will be as follows, where each `RUN` contains the training for a specific combination of hyperparameters (either as part of a sweep, or as specified by `hyperparameters.conf`:
* `TRAINING_ROOT`
    - `campaign.conf`
    - `bin/`
    - `RUN1/`
        - `settings.conf`
        - `training/`
        - `settings_training/`
    - `RUN2/`
        - `[...]`
    - `[...]`

* `training` and `settings_training` will contain subdirectories, one for each neural network that is being trained. They will hold the settings for each neural network, the settings for its data preprocessing as well as the weights of the fully trained model.