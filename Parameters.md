# Configuration files
When setting up **AI-jack**, three configuration files are automatically generated: `config_main.R`, `config_apply.R`, and `config_plumber.R`. These files containing all settings affecting the functioning of **AI-jack**. The idea is that the used does not need to modify the different modules in any way, only alter the input parameters in the configuration files, returning a list object `set` to the workflow.

# Model config
## *Main parameters*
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

## *Technical parameters*
- `write_to_log`: a boolean inicating whether logs should be written to file or printed to consol?  
- `log_path`: path to logs  
- `num_cores`: number of CPU cores used
- `seed`: random seed  
- `min_mem_size`: minimum memory allocation to H2O-cluster
- `max_mem_size`: maximum memory allocation to H2O-cluster

## *File connection parameters*