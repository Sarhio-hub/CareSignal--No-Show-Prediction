# CareSignal--No-Show-Prediction
ISOM 835 Final Project - Predicting Medical Appointment No-Shows
Colab Notebook: https://colab.research.google.com/drive/1P1XYS0fBmUVwvOGnv8xeYUlcsa-DzzqE?usp=sharing


Project Summary :Missed medical appointments reduce clinic efficiency and delay care for other patients. This project develops a machine learning model that predicts which patients are most likely to miss their appointments using information available at the time of booking. The goal is not to replace human judgment but to help scheduling staff prioritize additional reminder calls when outreach resources are limited.

The Question
Can we predict whether a patient will miss an appointment at the time the appointment is booked?

Decision Supported:
Our project assumes the clinic follows a standard reminder process. Because staff resources are limited, scheduling staff can prioritize additional reminder calls for the highest-risk appointments.
We evaluateD a policy that targets the top 10% highest-risk appointments.

Dataset:
Healthcare No Shows Appointments Dataset (Kaggle) uploaded by iamtanmayshukla.

Original dataset:
106,987 appointments
15 variables

Data preparation:
Removed 5 records with invalid dates
Removed 37,154 same-day appointments
Final dataset: 69,828 appointments

Target variable:
No-show = 1
Attended = 0

Horizon:
1 to 179 days before appointment

Leakage Prevention
Because predictions are made at booking time, we removed variables that may contain future information. This ensures the model only uses information available when the appointment is scheduled.

Excluded features:
SMS_received
PatientId
AppointmentID
Date.diff


Features Used
Age
Gender
Scholarship
Hypertension
Diabetes
Alcoholism
Handicap
Neighbourhood
Lead Days

Models Evaluated:
Baseline Model: The baseline predicts attendance for every appointment.
Result: Accuracy: 71.45%
The baseline correctly predicts attendance for most appointments but fails to identify any future no-shows.

Logistic Regression:
Preprocessing:
StandardScaler for numerical variables
OneHotEncoder for categorical variables

Result: Accuracy: 71.48%
Logistic Regression produced individualized risk scores but only slightly improved overall accuracy.

Tuned Gradient Boosting:
Evaluation Design:

Chronological Train / Calibration / Test split
Time-based cross-validation
Hyperparameter tuning

Data Split:
Training: 42,583 appointments
Calibration: 1,961 appointments
Test: 4,552 appointments

The model was tuned using chronological cross-validation so that only past information was used to predict future appointments.

Final Model Performance:
ROC-AUC: 57.17%
Average Precision: 27.63%
Brier Score: 17.01%
Recall at Top 10%:	14.89%

Cross-validation ROC-AUC: 57.7%
Final test ROC-AUC: 57.2%
The similarity between these values suggests that the chronological cross-validation process provided a reliable estimate of future performance.

Interpretation:
ROC-AUC measures how well the model ranks high-risk appointments above low-risk appointments.
Average Precision measures how concentrated actual no-shows are within the model's prioritized list.
Brier Score measures how realistic and reliable predicted probabilities are.
Recall at Top 10% measures how many future no-shows can be identified when outreach is limited to the highest-risk appointments.

Business Recommendation
Use predicted no-show probabilities to prioritize additional reminder calls for the highest-risk appointments.

Comparison:
Method	Recall at Top 10%
Longest Waiting Time Rule	10.49%
CareSignal Model	14.89%

The CareSignal model identifies approximately 42% more future no-shows than the waiting-time rule while using the same outreach capacity.
Because clinics have limited resources, this approach helps staff focus reminder efforts on patients who are more likely to miss appointments.

Trust and Limitations
SHAP analysis identified the following as the strongest drivers of predicted risk:
Alcoholism status
Age
Scholarship status
Lead Days
Neighbourhood indicators

These factors explain how the model generates predictions but should not be interpreted as causes of no-shows.

Confidence Check:
Highest predicted no-show probability: 47.6%
Lowest predicted no-show probability: 10.3%

No appointment received an extremely high-risk prediction. The model identifies relative risk rather than predicting no-shows with certainty.

Limitations:
Most future no-shows are still missed. 
Important factors such as transportation issues, work conflicts, family emergencies, weather, and forgetting appointments are not available in the dataset.
Model performance differs across patient groups.
Risk scores should only be used to support outreach decisions.

The model should never be used to:
Deny care
Cancel appointments
Restrict access to medical services
Visualizations

This repository includes:
Model performance charts
Calibration plot
SHAP waterfall plots
Error analysis by patient group


All visualizations can be found in the visualizations folder.

Files Included
CareSignal_Project.ipynb 
memo.pdf 
visualizations folder 
README.md 
Google Colab Notebook

How to Run
Download or clone this repository.
Open CareSignal_Project.ipynb in Google Colab.
Run the notebook.


Tools Used:
Python
Pandas
NumPy
Scikit-Learn
SHAP
Matplotlib
Seaborn
Google Colab

Authors:
CareSignal Team

Final Recommendation
While no-show prediction remains challenging, the model helps identify higher-risk appointments and allows clinics to use limited reminder-call resources more effectively. The model should be viewed as a decision-support tool rather than an automated decision maker.
