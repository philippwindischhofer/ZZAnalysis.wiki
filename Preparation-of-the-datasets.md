Before any further steps can be started, the raw MC (and CR) data have to be processed. This involves the following steps:
* Assigning each event randomly to either the training, validation or test dataset. These three samples are kept in separate files.
* Masking ZZMass in the region below 150GeV. The masked variable is stored in `ZZMass_masked`. Only this masked version is available as input to the classifier, in order not to make the classification performance (inadvertently) dependent on the Higgs mass hypothesis. This is important since the signal model used in the analysis treats the Higgs mass as a free parameter.
* Computing MELA discriminants that will also be available as inputs. This involves the production-mode discriminants used by the current classification algorithm, as well as several new ones that discriminate between `WHh-ZHh`, `VBF2j-WHh`, `VBF2j-ZHh`. These are obtained by combining the pre-computed matrix elements in the right way.

randomization, augmentation of the original trees with additional input variables (masked mzz, mela), preparation of the working directory, 

definition of event categories, determination of the input variables