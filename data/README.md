# Data

## Included Data File

The replication and machine-learning extension use:

```  
data/master_data_file.dta
```

The dataset is included in this repository, so no separate download is required.

The dataset accompanies:

Decarolis, Francesco. 2015. “Medicare Part D: Are Insurers Gaming the Low Income Subsidy Design?” *American Economic Review*, 105(4), 1547–1580.

Dataset DOI:

```  
https://doi.org/10.1257/aer.20130903
```

No other external data files are required.

The Python scripts construct the analysis variables and region-year dataset from `master_data_file.dta`.

Run the replication from the repository root using:

```bash
python code/replication.py
```

Then run the machine-learning extension using:

```bash
python code/ml_extension.py
```

Both scripts use relative file paths. The dataset must remain at:

```  
data/master_data_file.dta
```

Nothing in the Python scripts or `requirements.txt` needs to change.
