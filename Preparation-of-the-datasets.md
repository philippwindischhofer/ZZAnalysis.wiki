Before any further steps can be started, the raw MC (and CR) data have to be processed. This involves the following steps:
* Assigning each event randomly to either the training, validation or test dataset. These three samples are kept in separate files.
* Masking ZZMass in the region below 150GeV. The masked variable is stored in `ZZMass_masked`. Only this masked version is available as input to the classifier, in order not to make the classification performance (inadvertently) dependent on the Higgs mass hypothesis. This is important since the signal model used in the analysis treats the Higgs mass as a free parameter.
* Computing MELA discriminants that will also be available as inputs. This involves the production-mode discriminants used by the current classification algorithm, as well as several new ones that discriminate between `WHh-ZHh`, `VBF2j-WHh`, `VBF2j-ZHh`. These are obtained by combining the pre-computed matrix elements in the right way. In addition, the background discriminant D_bkg is computed. All discriminants are stored in separate branches in the Tree, to have them easily accessible during the upcoming steps.

These steps are handled by [this shell script](https://github.com/philippwindischhofer/ZZAnalysis/blob/experimental/AnalysisStep/test/Control/prepare_data.sh). Call it like `sh prepare_data.sh MC_ROOT MC_PREPARED_ROOT`. `MC_ROOT` is the root of the raw MC directory tree, `MC_PREPARED_ROOT` is am empty, already existing (!) directory that will contain the output. The output directory tree follows exactly that of the raw MC.

randomization, augmentation of the original trees with additional input variables (masked mzz, mela), preparation of the working directory, 

definition of event categories, determination of the input variables