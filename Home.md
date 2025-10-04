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
- Splitting the dataset into two parts: X (independent variables) and y (which was the only target column “koi_disposition”) (dependent variable).
- Submitting the training and test data to a scaling function StandardScaler, which normalized the data within the same range of values.
- Creating two sets of data: 70% of the data were randomly split for training and 30% for testing.
- Creating a seed to generate the same random number every time to ensure the algorithm always ran on the same random numbers.

Results from https://www.mdpi.com/2079-9292/13/19/3950#B25-electronics-13-03950  
Stacking achieved the best performance among all of the algorithms  
From these nine tested algorithms, five combinations of estimators were created. They were based on the algorithms’ accuracy performances and variation in the union of Ensemble and non-Ensemble algorithms. The proposed estimators were as follows.
- LGBMC Classifier + Gradient Boosting: Two Ensemble algorithms with high accuracy performance;
- Neural Network + K Nearest Neighbor + Decision Tree: Three non-Ensemble algorithms;
- Random Forest + Gradient Boosting + LGBMC Classifier + XGBC Classifier + Adaboost: Five - - Ensemble algorithms;
- Random Forest + Naive Bayes: An Ensemble and non-Ensemble algorithm;
- Random Forest + Adaboost: Two Ensemble algorithms.
Stacking with Estimator 1 achieved the best performance among all in terms of accuracy with 83.08%  
The Random Forest algorithm, which joins decision trees, obtained the third-best accuracy among the five algorithms when implemented with its initial hyperparameter values. Random Forest achieved 82.25% of accuracy. This algorithm is simple to implement and has good predictive performance.  
All algorithms managed to reach an accuracy greater than 80%  

