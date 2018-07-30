Before any further steps can be started, the raw MC (and CR) data have to be processed. This involves the following steps:
* Randomizing the order in which the events are stored in the ROOT files.
* Masking ZZMass in the region below 150GeV. The masked variable is stored in `ZZMass_masked`. Only this masked version is available as input to the classifier, in order not to make the classification performance (inadvertently) dependent on the Higgs mass hypothesis. This is important since the signal model used in the analysis treats the Higgs mass as a free parameter.
* Computing MELA discriminants that will also be available as inputs. This involves the production-mode discriminants used by the current classification algorithm, as well as several new ones that discriminate between `WHh-ZHh`, `VBF2j-WHh`, `VBF2j-ZHh`. These are obtained by combining the pre-computed matrix elements in the right way. In addition, the background discriminant D_bkg is computed. All discriminants are stored in separate branches in the Tree, to have them easily accessible during the upcoming steps.

These steps are handled by [this shell script](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Control/prepare_data.sh). Call it like `./prepare_data.sh --source /path/to/MC_180218/ --dest /path/to/MC_180218_prepared`. Here, `--source` is the root of the raw MC directory tree, `--dest` specifies the directory that will contain the output. The output directory tree follows exactly that of the raw MC. This script will launch several jobs on the batch system specified in the script.

Next, if you will be interested in computing the systematic uncertainties induced by the categorization (this will be done in the very last step), you need to run [prepare_systematics.py](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Python/prepare_systematics.py). This will create six duplicates of each MC file contained in the tree. These six files will correspond to variations (UP and DOWN) of the jet energy scale (`*_JEC_UP`, `*_JEC_DN`), the B-tagging scale factors (`*_BTag_UP`, `*_BTag_DN`) and the lepton energy scale (`*_LEC_UP`, `*_LEC_DN`).
* To create these files, run `./prepare_systematics.sh /path/to/MC_180218_prepared`.

Once these basic preparatory steps have been completed, the next step will be to extract the training, validation and test datasets and put them into the correct format. These steps are handled by [this Python script](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Python/prepare_workdir.py).
* First, create a new folder `WORKDIR_ROOT` that will hold the final training, validation and test datasets.
* The process will be controlled by a configuration file `settings.conf` which must be placed in the newly created folder. It will contain the information about training, validation and test dataset sizes (as percentages of the original samples). The configuration file will contain a section specifying general settings:
```
[Global]
# global source dir for the files
source_dir = MC_PREPARED_ROOT
root_file_name = ZZ4lAnalysis.root
chunk_size = 10000000 
```
* Most entries should be self-explanatory. As part of the process, the training, validation and test datasets will be split into chunks with a size on disk of at most `chunk_size`. The value above corresponds to roughly 10MB. This will be important later during the computation of the values delivered by the neural networks.
* For each file that is to be used during the training, the configuration file must contain a section like the following. Note: the name of the section will be the name of the resulting training dataset, it _need not_ be the name of an already existing file!
```
# this is to define the individual training datafiles and their relative composition
[TRAINING_DATASET_NAME]
source = FILE1; FILE2; [...] # files that contribute to this training dataset
train_val_split = 0.5; 0.5; [...] # split between the training and the validation section
val_test_split = 0.75; 0.5; [...] # split between the validation and the testing section
```
* With the config file in place, run `./prepare_workdir.sh --source /path/to/MC_180218_prepared --dest /path/to/training_data/`. This will create the following directory structure in `/path/to/training_data/`:
   * `WORKDIR_ROOT`
      - `settings.conf`
      - `training/`
      - `validation/`
      - `test/`
      - `training_chunks/`
      - `validation_chunks/`
      - `test_chunks/`
      - `trainval/`
      - `temp/`
* The folders `training`, `validation` and `test` will contain the respective datasets, extracted from the original files in the proportions set forth in the configuration file. The directories `training_chunks`, `validation_chunks` and `test_chunks` will hold their chunked versions. `trainval` holds the `hadd`ed version of `training` and `validation`. It is this latter form that will actually be useful for the training. `temp` can safely be deleted after the completion of these steps.
* At this step, all preparatory steps have been completed, the working directory that holds the correctly formatted data is available, and the training can be started.

To see how these steps integrate into a complete training campaign, have a look at [this page](https://github.com/philippwindischhofer/ZZAnalysis/wiki/Example-campaign:-predefined-values-for-hyperparameters-and-input-variables).