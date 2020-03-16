# Data requirements
<p style='text-align: justify;'>
The <b>AI-jack</b> is primarily intended to be used for ML-project management in production. This means that while there are some pre-processing steps taking place, there is no functionality for data engineering, which is typically needed <em>before</em> modelling. That is, the intention is that the initial data analysis, investigation and engineering (including feature extraction/engineering) has been done prior to using <b>AI-jack</b>. One clear reason for this is that data engineering is not easily generalised; it depends on the data what manipulations are needed / are most usefull. 
</p>

# Data connections
<p style='text-align: justify;'>
The <b>AI-jack</b> can be parameterised to integrate seamleasly with MS SQL Server (or any other SQL database). This means that the source data is read directly from the DB and logs, model execution details, versions, results, and predictions are written back to the DB. 
</p>

<p style='text-align: justify;'>
A light-weight option to using a DB-connection is to operate on a local file system, which can also reside on a remote host virtual machine. In this case source files, logs, models, results, and predictions are written to local directories.
</p>

# Variable types
<p style='text-align: justify;'>
If the <b>AI-jack</b> is run using local files, the <code>source_model</code> directory should contain the source data file in <code>.csv</code> format (by default <code>;</code> separation is assumed). Two columns are also assumed by default: each row needs to have an ID, specified by <code>id</code> column (this can be changed in the settings), and a column <code>test_train_val</code>, which indicates whether a row is assigned to model training, testing, or validation. If these are missing, they will be added automatically (a dummy ID is created and a random data split is added).
</p>

<p style='text-align: justify;'>
Additionally, a text file (typically either <code>.txt</code> or <code>.csv</code>) containing a two-column table of variable names (<code>COLUMN_NAME</code>) and their data types (<code>TYPE_NAME</code>) (the column names can be specified in config). The idea here is to make sure the data types will be formated correctly in R.
</p>

<p style='text-align: justify;'>
If the types-file is written in csv-format, one needs to make sure that the <code>model_name_part</code> parameter string can be fully matched with the file name of the data-file (e.g., <code>model_name_part = "Churn"</code> and file name <code>churn_2020.csv</code>). This is because the relevant files are automatically searched from the "source" directories. The same applies if there are several types-files in the same directory; the correct one is found by matching the <code>model_name_part</code> to the file name. The types-file should have the same column separator as 
the data file (given by the <code>file_sep</code> parameter in config).
</p>

<p style='text-align: justify;'>
Importantly, the data types should follow SQL convention. If data is taken from an SQL database, datatypes are read automatically from the source. Types among "bigint", identity" and "char"
will be casted to <code>character</code>, those among "bit", "varchar", and "nvarchar" will be casted to <code>factor</code>, those among 
"int", "float", "numeric", and "real" will be casted to <code>numeric</code>, and those among "datetime", "date", "time" will be casted to 
<code>character</code>.
</p>