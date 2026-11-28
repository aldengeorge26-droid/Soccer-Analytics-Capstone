# Prepared shots data

`pre_processing_04.ipynb` and `EDA_unsupervised_05.ipynb` both read `output/initial_eda_receipt_features.csv`. Open the notebooks from the folder containing `output/` so that the relative path resolves.

The verified CSV is already in DSE6311. On a fresh checkout, follow the data acquisition and preparation steps in `load_statsbomb_data_01.ipynb` and `initial_eda_02.ipynb`. EDA 02 writes the CSV after excluding the six shots with invalid receipt links. The prepared CSV is generated locally.

The CSV should contain 37,443 shots. The chronological split should put 29,895 shots from 1,213 matches before April 2, 2016 in training. EDA 05 uses those training shots to reproduce Tables 1, 2, B9 and B10.
