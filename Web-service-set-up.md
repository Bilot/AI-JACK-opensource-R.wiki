<p style='text-align: justify;'>
Given that there are trained models to apply, one can easily expose such a model as an API, using <code>plumber</code>. This requires:
</p>

- a script file `plumber_core.R` that defines the API logic  
- configuration file `config_plumber.R`  
- a parameter string for calling the API  

<p style='text-align: justify;'>
The parameter string consists of three parts:
</p>

- Feature values: `param <- "param=val1#val2#val3#val4"`  
- Feature names: `param2 <- "param2=nam1#nam2#nam3#nam4"` 
- Feature data types: `"param3=f#n#n#f"` (f = factor, n = numeric, etc.)  

<p style='text-align: justify;'>
If the data to query exists in a file, the parameter string can be generasted using the <code>parse_params()</code> function:
</p>

```r
parse_params(file_path = "path_to_file",
             row = 1,set = set)
```

<p style='text-align: justify;'>
The API can be exposed with the following commands:
</p>

```r
# Create Plumber router:
r <- plumber::plumb('control/plumber_core.R')

# Expose endpoint:
r$run(host='0.0.0.0', port=8000, swagger=TRUE)
```

<p style='text-align: justify;'>
which will open the API in <code>localhost:8000</code>.
</p>

<p style='text-align: justify;'>
When the endpoint is set up and running, it can be queried from the command line as follows:
</p>

```bash
curl --data "param=val1#val2#val3#val4&param2=nam1#nam2#nam3#nam4&param3=f#n#n#f" "http://localhost:8000/predict"
```

<p style='text-align: justify;'>
The result will be written either to a results table ("output_plumber/predictions.csv") or to SQL database table, depending on the settings.
</p>