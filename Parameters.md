# Configuration files
When setting up **AI-jack**, three configuration files are automatically generated: `config_main.R`, `config_apply.R`, and `config_plumber.R`. These files containing all settings affecting the functioning of **AI-jack**. The idea is that the used does not need to modify the different modules in any way, only alter the input parameters in the configuration files, returning a list object `set` to the workflow.

# Model config
## *Main parameters*
### Input/Output:
- `project_path`: file path to the project folder  
- `use_db`: should data-base connection be used?  
- `label`: name of the label (target) column in the data  
- `model_name_part`: name for the project (preferrably short)  
- `id`: name of the ID column in the data (needs to be given even if the data does not contain one; in such a care this will be generated automatically)  
- `test_train_val`: name of the column containing data split (needs to be given even if the data does not contain one; in such a care this will be generated automatically)
- `labeliscategory`: a boolean indicating whether the label is categorical or not  
- `model_path`: path to stored models  
- `result_path`: path to modeling output  
- `append_predicts`: a boolean indicating whether predictions for validation data should be appended or overwritten to the result table?  

### Technical parameters
- `write_to_log`: a boolean inicating whether logs should be written to file or printed to consol?  
- `log_path`: path to logs  
- `num_cores`: number of CPU cores used
- `seed`: random seed  
- `min_mem_size`: minimum memory allocation to H2O-cluster
- `max_mem_size`: maximum memory allocation to H2O-cluster

## *File connection parameters*
### Files
- `data_path`: path to modeling data file (automatically set)  
- `type_path`: path to data types file (automatically set)  
- `file_sep`: column separator  
- `file_dec`: decimal character  
- `file_fread`: a boolean indicating whether `fread` from package `data.table` should be used for file reading?  
- `file_fwrite`: a boolean indicating whether `fread` from package `data.table` should be used for file writing?  

### Variable types  
- `file_path`: automatically set  
- `name_column`: name of the name column in the file  
- `type_column`: name of the type column in the file  
- `types_from_database`: automatically set  

## *CSV connection parameters*
### Data read
- `file_path`: automatically set  
- `file_sep`: automatically set  
- `file_na`: NA-coding in source file  
- `file_fread`: automatically set  
- `file_dec`: automatically set  
### Result output
- `prefix`: path prefix  (automatically set)
- `exec`: file name for excution info  
- `coef`: file name for regression coefficients  
- `acc`: file name for model performance  
- `cols`: file name for data columns  
- `metad`: file name for metadata  
- `war`: file name for errors/warnings  
- `model`: file name for models  
- `imp`: file name for feature importance  
- `val`: file name foe predictions for validatrion data  

## *ODBC connection parameters*
### SQL server 
- `server_r`: data source server name  
- `database_r`: data source database name  
- `table_r`: Source table/view name  
- `user_r`: Source user name  
- `user_pw_r`: Source user password  
- `server_m`: Result server name (models)  
- `database_m`: Result database name (models)  
- `server_p`: Result server name (predictions)  
- `database_p`: Result database name (predictions)  
- `server_v`: Result server name (validation)  
- `database_v`: Result database name (validation)  
- `con_string`: database connection string  
- `query_r`: SQL query for extracting the data from DB  

### Result table names
- `exec`: name of the excution info table in DB
- `coef`: name of the regression coefficients table in DB
- `acc`: name of the model performance table in DB
- `cols`: name of the data columns table in DB
- `metad`: name of the metadata table in DB
- `war`: name of the errors/warnings table in DB
- `model`: name of the models table in DB
- `imp`: name of the feature importance table in DB
- `val`: name of the predictions for validatrion data table in DB

## *Data transformation parameters*
### `trans_entropy`
- `jitter_factor`: amount of random variation added to ease splitting by MDLP  
- `skip_na`: a boolean indicating whether NA's should be skipped or not  

### `stat_correlation`
- `filter_type`: how to handle missing values? (default = "pairwise.complete.obs")  

### `trans_classifyNa`
- `limit`: minimum number of NA's to trigger classification  

### `split_data`
- `prop_train`: what proportion to assign to training (if not pre-defined)  
- `prop_test`: what proportion to assign to testing; should be less than `1 - prop_train` (if not pre-defined) 

## *Modelling parameters* 
- `label`: label column, automatically set  
- `discretize`: a boolean indicating whether the data should be discretised  
- `cols_not_included`: list of columns not used in modelling. By default, these are set to `label`, `id`, and `traon_test_val`  
- `train_models`: list of models to be trained. Allowed options: `"glm"`,`"randomForest"`, `"decisionTree"`, `"deeplearning"`, `"automl"`, `"gbm"`, and `"xgboost"`  
- `acc_metric_reg`: performance metric used for regression  
- `acc_metric_class`: performance metric used for classification  
- `probth`: cut-off value for classifying probabilities  
- `random_seed`: random seed value  

### General Model Training Parameters
- `stopping_metric`: automatically set  
- `stopping_rounds`: how many iterations of no improvement before early stopping is invoked  
- `stopping_tolerance`: how much improvement is allowed to not invoke early stopping  
- `strategy`: parameter search strategy  
- `random_seed`: automatically set  
- `score_tree_interval`: Score the model after every so many trees. Disabled if set to 0  

### Model Optimization Parameters
#### GLM model
- `alpha`: distribution of regularization between the L1 (Lasso) and L2 (Ridge) penalties. A value of 1 for alpha represents Lasso regression, a value of 0 produces Ridge regression, and anything in between specifies the amount of mixing between the two  
- `lambda_min_ratio`: minimum lambda used in lambda search, specified as a ratio of lambda_max (the smallest lambda that drives all coefficients to zero)
- `nfold`: number of folds for K-fold cross-validation  
- `family`: error distribution family. If label is categorical, set to `"binomial"`, otherwise set to  `"gaussian"`  

#### Other models
Please refer to [H2O documentation](http://docs.h2o.ai/h2o-tutorials/latest-stable/index.html).