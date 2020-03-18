# Data
<p style='text-align: justify;'>
The <code>data_read()</code> function handles the retrieval of raw data from the specified source. When writing output, either <code>write_db()</code> or <code>write_csv()</code> will be used, depending on the data connection. 
</p>

## *Functions*
<p style='text-align: justify;'>
**`read_csv`**: Reads a specified data file (in `.csv` format) from disk, returning a `data.frame`.
</p>

<p style='text-align: justify;'>
**`read_db`**: Sends a spefieid query to a specified SQL-db and collects a `data.frame`.
</p>

<p style='text-align: justify;'>
**`read_variabletypes`**: If data is read from csv this module reads an additional text file to define variable types and column names.
</p>

<p style='text-align: justify;'>
**`write_csv` / `write_db`**: Writes results into files / SQL-db.
</p>

# Statistics
<p style='text-align: justify;'>
In the workflow, the <code>prep_results()</code> function (among other operations) generates a standard statistical summary of the data, which will be outputted to a <code>metadata</code> table. In turn, the <code>calculate_stats()</code> function calculates other statistics on the data (only correlation implememted).
</p>

## *Functions*
<p style='text-align: justify;'>
**`stat_correlartion`**: This function calculates correlation matrices from the data, using either `"pearson"`, `"spearman"`, or `"kendall"` method. Note that the `"kendall"` method is computationally intensive and should thus be avoided with large data sets.
</p>

# Transformations
<p style='text-align: justify;'>
The following transformation routines are available:
</p>

- Classify numeric features with missing values (`trans_classifyNa`)  
- Drop constant features (`trans_delconstant`)  
- Drop equal (redundant) features (`trans_delequal`)  
- Replace special characters in nominal features and feature names (`trans_replaceScandAndSpecial`)  
- Discretise continuous features, based on entropy (`trans_entropy`)

<p style='text-align: justify;'>
**`trans_classifyNA`**: This transformation is used, when there are too many missing values (`NA`'s) in continuous variables, such that imputation is not an option. The module replaces negative values with `Under0`, zeros with `0`, positive values with `Over0` and `NA`'s with `Missing`. Finally, the resulting character variable is coded as a factor.
</p>
<p style='text-align: justify;'>
**`trans_deleteConstant`**: This transformation simply removes variables from the data that contain no variation and thus contain no predictive information.
</p>
<p style='text-align: justify;'>
**`trans_deleteEqual`**: This transformation deletes columns that are equal and thus contain redundant information. Columns with lower indexes are deleted. The module returns a list, where the first object is the data frame with equal columns deleted and the second object is a vector containing the deleted columns.
</p>
<p style='text-align: justify;'>
**`trans_replaceScandAndSpecial`**: This transformation is used to clean the data of any Scandinavian or other special characters. 
</p>
<p style='text-align: justify;'>
**`trans_entropy`**: This transformation discretisize continuous variables using entropy. If this is not possible (no cut-points can be found), the module returns `NULL`. Otherwise returns a list of discretized data, new variables created, and the cut-points.
</p>

<p style='text-align: justify;'>
The transformation step is handled by the <code>do_transforms()</code> function, except for <code>trans_entropy</code>, which is call by the <code>entropy_recategorization()</code> function. Recategorised data will be constructed and used in models, if the parameter <code>set$model$discretize</code> is set <code>TRUE</code>. Also, function <code>create_split()</code> will be called in the workflow, if the raw data does not contain a column specifying data split. 
</p>

# Modeling
<p style='text-align: justify;'>
Currently, the following supervised modelling methods are available:
</p>

- linear models (`glm`) with `h2o.glm`  
- decision tree (`decdecisionTree`) with `h2o.randomForest` (`n_trees = 1`)  
- random forest (`randomForest`) with `h2o.randomForest`  
- gradient boosting (`gbm`) with `h2o.gbm`  
- extreme gradient boosting (`xgboost`) with `h2o.xgboost`  
- deep learning (`deeplearning`) with `h2o.deeplearning`  
- autoML (`automl`) with `h2o.automl`  

<p style='text-align: justify;'>
In addition, deep learning is also possible to run in unsupervised form, by using it in <code>autoencoder</code> form.
</p>

<p style='text-align: justify;'>
The <code>create_models()</code> function handles hyperparameter optimisation (training with <code>train</code>-split and validating with <code>test</code>-split) as well as re-fitting the best model (on both the <code>train</code>- and <code>test</code>-split, except for deep learning).
</p>

# Application
<p style='text-align: justify;'>
Batch application of specified models is simply handled by the application-workflow. 
</p>

## *Functions*
<p style='text-align: justify;'>
**`list_models`**: This function simply lists available models. Currently only works for local results tables.
</p>

<p style='text-align: justify;'>
**`create_prediction`**: This function uses a given `data.frame` and applies a specified predictive model to that data. Model predictions are written to a `.csv` file or SQL-db, depending on the settings. The function automatically handles any necessary transformations to the input data. The default behaviour is to use models stored as MOJO objects. It is also possible to use native H2O models, but this is not recommended as the logic will break as soon as the h2o-version changes. 
</p>

<p style='text-align: justify;'>
**`make_prediction`**: A wrapper function calling `create_prediction`.
</p>