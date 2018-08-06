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
3. run the input feature selection
```
./run_input_feature_selection.sh --dest /path/to/output/folder/ --name $NAME --workdir /path/to/training_data/ --threshold $THRESHOLD --mela
```
Here, `$NAME` is the name by which this selection of input variables should be referenced, `$THRESHOLD` is a numerical value between 0.0 and 1.0, controlling how "tight" the selection should be (a value of 1.0 automatically accepts *all* available input variables, a value of 0.0 accepts none). The option `--mela` also allows kinematic discriminants as input parameters.

4. plot the input feature selection ("QR-Code plot"):
```
./run_input_feature_plotting.sh --dest /path/to/output/folder/ --name $NAME
```