The definition of event categories and their properties is made globally. The entire information is stored in the configuration file `ZZAnalysis/AnalysisStep/test/Python/trainlib/categories.conf`.

Each event category is defined implicitely by specifying a MC file that contains simulated events according to its *intended* composition. Central to Bayesian classification, the event categories are paired up, and all pairs are treated separately in all subsequent steps. Therefore, the second crucial piece of information concerns precisely how this pairing should be done.

Ultimately, a neural network will be trained on each pair of categories, to implement a scalar-valued function that is monotonous in the corresponding likelihood ratio. Now, there exist several possibilities: on the one hand, a single neural network can be used to implement the desired function, based on the complete training dataset associated to the two categories.
On the other hand, in some cases it may be desirable to employ multiple networks, each operating on a specific region of "event space". Likewise, the total training dataset gets partitioned into a number of mutually exclusive subsets, one for each network.

To specify how two defined categories are matched, we introduce the concept of so-called "endpieces". These are best imagined as some sort of "connectors" assigned to a category. A category can have arbitrarily many different endpieces. Each endpiece specifies a different splitting of the event space of that category into its components.
When two categories are matched, the endpieces available for them are compared. If both categories have endpieces that are compatible with each other, the partitioning of the event space that is prescribed by them gets implemented.

As an example, let's look at the following snippet of `categories.conf`
```
[...]

# ==================================================================================================
# section to define endpieces that will be used for the pairing of categories
# ==================================================================================================
[jets_exclusive]
name = 2|1|0j
components = 2j; 1j; 0j

[2j]
name = 2j
public_name = 2j
cut = lambda row: row["nCleanedJetsPt30"] >= 2
default_variables_periodic = periodic_variables
default_variables_nonperiodic = nonperiodic_variables

[1j]
name = 1j
public_name = 1j
cut = lambda row: row["nCleanedJetsPt30"] == 1
default_variables_periodic = periodic_variables
default_variables_nonperiodic = nonperiodic_variables

[0j]
name = 0j
public_name = 0j
cut = lambda row: row["nCleanedJetsPt30"] == 0
default_variables_periodic = periodic_variables
default_variables_nonperiodic = nonperiodic_variables

[jets_inclusive]
name = 210j
components = 210j

[210j]
name = 210j
public_name = 
cut = lambda row: True
default_variables_periodic = periodic_variables
default_variables_nonperiodic = nonperiodic_variables
# ==================================================================================================

# ==================================================================================================
# section to define the categories themselves
# ==================================================================================================
[categories]
category_names = VBF; WHh; ZHh; ZHl; WHl; ZHMET; ttHh; ttHl; ggH; ZX; qq

[VBF]
endpieces = jets_exclusive; jets_inclusive
training_data = VBFH125: trainlib.cuts.no_cut

[ggH]
endpieces = jets_exclusive; jets_inclusive
training_data = ggH125: trainlib.cuts.no_cut

[...]

```

The section `[categories]` defines the set of event categories by specifying their names. The detailed specification of these categories is given in the subsequent sections, one for each category: the field `training_data` specifies the file holding the corresponding MC data as well as any cut that should be applied to the events. This is not needed for `VBF` and `ggH` in the example above, but becomes important for events belonging to `WH-hadr.` and `WH-lept.`, which are contained in the same file and thus need to be separated in this way. The field `endpieces` defines the list of endpieces that this category should have. The `VBF` and `ggH` categories have two endpieces each, namely `jets_exclusive` and `jets_inclusive`.

The endpieces themselves are defined at the beginning of the configuration file. Again, each endpiece is described by a separate section, carrying its identifier. These sections define a short name for each, and also give the list of *endpiece components*, i.e. specify the individual sets into which the training dataset is to be split. In a similar manner, each endpiece component is fully defined by its own section in the configuration file. These specify their internal name (`name`), the name which should appear in the names of the resulting discriminants (`public_name`), as well as the cuts belonging to this component. Furthermore, lists of default variables can be specified. These are then used as input to the corresponding neural networks, unless specified differently (i.e. by making use of the parameter `--inputs` of `run_distributed_training.sh`).