Before any further steps can be started, the raw MC (and CR) data have to be processed. This involves the following steps:
* Randomizing the order in which the events are stored in the ROOT files.
* Masking ZZMass in the region below 150GeV. The masked variable is stored in `ZZMass_masked`. Only this masked version is available as input to the classifier, in order not to make the classification performance (inadvertently) dependent on the Higgs mass hypothesis. This is important since the signal model used in the analysis treats the Higgs mass as a free parameter.
* Computing MELA discriminants that will also be available as inputs. This involves the production-mode discriminants used by the current classification algorithm, as well as several new ones that discriminate between `WHh-ZHh`, `VBF2j-WHh`, `VBF2j-ZHh`. These are obtained by combining the pre-computed matrix elements in the right way. In addition, the background discriminant D_bkg is computed. All discriminants are stored in separate branches in the Tree, to have them easily accessible during the upcoming steps.

These steps are handled by [this shell script](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Control/prepare_data.sh). Call it like `sh prepare_data.sh MC_ROOT MC_PREPARED_ROOT`. `MC_ROOT` is the root of the raw MC directory tree, `MC_PREPARED_ROOT` is am empty, already existing (!) directory that will contain the output. The output directory tree follows exactly that of the raw MC. This script will launch several jobs on the batch system specified in the script.

Next, if you will be interested in computing the systematic uncertainties induced by the categorization (this will be done in the very last step), you need to run [prepare_systematics.py](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Python/prepare_systematics.py). This will create six duplicates of each MC file contained in the tree. These six files will correspond to variations (UP and DOWN) of the jet energy scale (`*_JEC_UP`, `*_JEC_DN`), the B-tagging scale factors (`*_BTag_UP`, `*_BTag_DN`) and the lepton energy scale (`*_LEC_UP`, `*_LEC_DN`).
* To create these files, run `python prepare_systematics.py PREPARED_ROOT`.

Once these basic preparatory steps have been completed, the next step will be to extract the training, validation and test datasets and put them into the correct format. These steps are handled by [this Python script](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Python/prepare_workdir.py).
* First, create a new folder that will hold the final training, validation and test datasets.
* config file that specifies which files need to be split in which proportions etc.

randomization, augmentation of the original trees with additional input variables (masked mzz, mela), preparation of the working directory, 

definition of event categories, determination of the input variables