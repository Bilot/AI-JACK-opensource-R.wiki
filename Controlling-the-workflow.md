# Configurations
<p style='text-align: justify;'>
The <code>control</code> folder is intended to contain configuration files that are used for parameterising (<code>config</code> files) <b>AI-jack</b> and handling workflow (<code>main</code> files). For example, the <code>config_model.R</code> file is used to make several specifications regarding data handling, model fitting, and file management. However, to make more detailed adjustments, e.g., to model fitting behaviour, one needs to make changes to the source code.
</p>

<p style='text-align: justify;'>
In contrast, there is typically no need to modify the <code>main_model.R</code> and <code>main_apply.R</code> files, as these only execute either model training or model application workflows, respectively.  
</p>

<p style='text-align: justify;'>
The minimum requirement for adjusting the <code>config_model.R</code> 
file for model training is to:
</p>

- set the `project_path` variable as the path to the directory used in `init_aijack()` function   
- in `set$main`, set `label` as the name of the target column in the data  
- in `set$main`, set `model_name_part`to a name appearing in outputs  
- in `set$main`, set `id` as the name of an ID-column in the data (a columns with this name will be created, if missing)  
- in `set$main`, set `test_train_val` as the name of a column indicting to which data split (either 1 = 'train', 2 = 'test', 3 = 'validation') each row belongs to (if missing, a column with this name will be created automatically, containing a data split)  
- in `set$main`, set `labeliscategory` to either `TRUE`/`FALSE` according to the type of the label column (this is checked in the workflow)  
- in `set$model`, give a vector in `train_models` to indicate which models should be trained  

# Workflows

<p style='text-align: justify;'>
When the parameterisation has been done approprietly, the modeling workflow can be automised by scheduling the execution of the <code>main_model.R</code> script. Similarly, scheduling the execution of the <code>main_apply.R</code> script, it is possible to automate batch application of a specified model on new data. 
</p>

<p style='text-align: justify;'>
One also needs to make sure that the control <code>.R</code>-files are located in the <code>control</code>-folder in the project directory and that the working directory is set to the project directory (this can be set automatically in the workflow, given that the correct path is specified in the settings). 
</p>

To execute a workflow from command line, simply run the following command in your project path: 

```r
Rscript main_model.R 
```
