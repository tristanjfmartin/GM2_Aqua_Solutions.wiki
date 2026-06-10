# Individual Report
## Aidan O'Donnell (ao565)

## Introduction

In week 1 we were faced with an expansive research domain; the ambition to provide safe water for all is not new, and has been approached from many angles. Our initial focus was to try and break the problem down and identify where existing approaches fell short. This was done jointly through much reading and many meetings and discussions, and produced an outline for our project which was iterated on throughout. We split the work into two subdomains, the data processing and the data collection. I led the former, though much was done through close collaboration. Together, these two subdomains form the core of our system architecture that is designed to be paired with a sensor node, such as that developed by Allen Chafa, for field deployment.

My early technical contributions involved running and analysing XGBoost training on the data we found. This informed much of our later plan, as we realised that there was a big absence of high quality data designed for this use. Throughout the rest of the project I worked to design a labelling algorithm that converts community illness reports into risk scores, enabling ML methods to be trained on incoming signal data. Then I produced an XGBoost model that was ready to run on future data that follows this labelling logic, with a synthetic data placeholder. I included evaluation metrics in the code, including SHAP analysis, and exported the model to C via m2cgen for deployment and offline inference.

In this report, I will evaluate each of the deliverables I have led and discuss how the work that I think should follow. The github is well documented with the README.md file explaining the break down and each folder and subfolder having its own markdown file to explain what work the file contains, so navigation should not be challenging.

## XGBoost Demo
[XGBoost notebook](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/Data/ML/Compressed%20Bootstrap/Compressed%20Boostrap%20Code.ipynb)
[Compressed C model](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/Data/ML/Compressed%20Bootstrap/water_quality_edge.c)

### Description
XGBoost classifier trained on 500 synthetic sensor readings with 5 features (pH, turbidity, chlorine residual, UV, ORP), labelled using threshold rules as risk/safe with confidences reflecting label certainty. It currently runs 100 trees, with a max depth of 3 and a learning rate of 0.3. It is designed to retrain on substitution of field data in a pandas dataframe form which has been labelled using the labelling algorithm discussed below. Code to create evaluation metrics, including a confusion matrix, ROC/AUC and SHAP feature importance, was added and a C export of the model was carried out.

### Success
Classifier carries out near perfect classification on the synthetic test set. This is to be expected as XGBoost is capable of working out non-linear threshold rules, importantly in contrast to other methods, such as logistic regression. The evaluation metrics support interpretability for non-technical users and validate our choice of the ML model. The C export was successful via m2cgen but this final step proved particularly difficult due to version incompatibilities, a problem frequently faced with fast developing coding spaces. Attempts with micromlgen, emlearn and treelite all failed.

### Next Steps
* Retrain on field data and evaluate performance as these come in. 
* Deploy to a real sensor node and ensure it runs smoothly. 
* Optimise model size, tree number and depth, and learning rate to find the optimum classification while remaining within the memory constraints of a suitable microcontroller.
* Add more features including time stamps, weather and seasonal variation. Some of our early XGBoost analysis indicated that more features makes a meaningful contribution to Model success.

## Labelling logic
[Labelling Logic](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/Data/Labelling/Labelling%20Logic.md)
### Design + Justification
A 7-day roll
### Next Steps

