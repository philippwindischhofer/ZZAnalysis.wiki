Prepare the working directory for the training, validation and test data:
```./prepare_data.sh --source /data_CMS/cms/wind/MC_180218/ --dest /data_CMS/cms/wind/workdir/CJLST_NTuples_prepared/
./prepare_systematics.sh /data_CMS/cms/wind/workdir/CJLST_NTuples_prepared/
./prepare_workdir.sh --source /data_CMS/cms/wind/workdir/CJLST_NTuples_prepared/ --dest /data_CMS/cms/wind/workdir/CJLST_NTuples_workdir/
```
Run the training
```
./run_distributed_training.sh /data_CMS/cms/wind/workdir/180718_testcampaign_all/ --workdir /data_CMS/cms/wind/workdir/CJLST_NTuples_workdir/
```
or
```
./run_distributed_training.sh /data_CMS/cms/wind/workdir/180718_testcampaign_all/ --workdir /data_CMS/cms/wind/workdir/CJLST_NTuples_workdir/ --inputs /data_CMS/cms/wind/InputConfigurations/combined_99_inputs_metfix.conf 
```
or
```
./run_distributed_training.sh /data_CMS/cms/wind/workdir/180718_testcampaign_all/ --workdir /data_CMS/cms/wind/workdir/CJLST_NTuples_workdir/ --inputs /data_CMS/cms/wind/InputConfigurations/combined_99_inputs_metfix.conf --hyperpars /data_CMS/cms/wind/HyperparameterConfigurations/hyperparams_selvars_leading_jets.conf 
```
Augment (i.e. apply) the trained neural networks to the existing CJLST trees
```
./run_distributed_augmentation_all.sh /data_CMS/cms/wind/workdir/180718_testcampaign_all/ --workdir /data_CMS/cms/wind/workdir/CJLST_NTuples_workdir/
```
Find the best prior values
```
./run_distributed_bayesian_prior_optimization.sh /data_CMS/cms/wind/workdir/180718_testcampaign_all/ --engine tree --ref /data_CMS/cms/wind/workdir/Mor18References/
```
Standalone benchmark
```
./run_distributed_benchmarking_allmasspoints.sh /data_CMS/cms/wind/workdir/180718_testcampaign_all/ --engine tree --ref /data_CMS/cms/wind/workdir/Mor18Reference/
./run_distributed_benchmarking_with_priors_allmasspoints.sh /data_CMS/cms/wind/workdir/180718_testcampaign_all/ --engine tree --ref /data_CMS/cms/wind/workdir/Mor18Reference/ --priors priors_bkg.txt
```
At this point, the classifier is ready to be used on the augmented files from within the CJLST C++ analysis code