# Diabetes prediction

[diabetes_prediction.py](diabetes_prediction.py) compares logistic regression and a random forest on the [Pima Indians Diabetes dataset](https://raw.githubusercontent.com/jbrownlee/Datasets/master/pima-indians-diabetes.data.csv).

## Run the comparison

```sh
python -m pip install pandas numpy scikit-learn
python diabetes_prediction.py
```

The script downloads the CSV each time it runs. It treats zeros in glucose, blood pressure, skin thickness, insulin and BMI as missing values. A zero in the pregnancies column stays a zero.

The train/test split preserves the proportion of each class. The script uses five-fold cross-validation on the training set to select the number and depth of trees. It prints the best settings, test accuracy, confusion matrix and per-class precision and recall.

This is a classification exercise. The results do not establish clinical validity.

## Other files

This repository also contains a copy of [SentinelVision](https://github.com/aayushpoudel877-collab/sentinelvision-waste-classifier). You can run the diabetes script independently of the image classifier.
