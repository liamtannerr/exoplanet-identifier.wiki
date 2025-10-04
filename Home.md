Welcome to the exoplanet-identifier wiki!
Columns to remove:
- rowid: A sequential number that identifies each row. A primary key of the dataset;
- kepid: A unique random number that identifies the possible exoplanet;
- kepoi_name: A second unique random number that identifies the possible exoplanet;
- kepler_name: Textual data naming the exoplanet;
- koi_pdisposition: Textual data that provide the best possible explanation of the data origin. Since the KOI had another column named koi_disposition, it was necessary to remove this column so as to not intervene in the prediction;
- koi_score: A value between 0 and 1 that indicates the confidence in the KOI disposition.
- “koi_teq_err1” and “koi_teq_err2”

- Only keep target column values candidate and confirmed 
-  rows containing false-positive values were removed 
- Transforming the target column “koi_disposition” into binary values
- Replacing missing values in the “koi_tce_delivname” column: The missing entries were replaced with the mean of all values present within this column. 
