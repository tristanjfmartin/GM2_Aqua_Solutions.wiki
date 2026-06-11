# Individual Report
## Aidan O'Donnell (ao565)

## Introduction

In week 1 we were faced with an expansive research domain; the ambition to provide safe water for all is not new, and has been approached from many angles. Our initial focus was to try and break the problem down and identify where existing approaches fell short. This was done jointly through much reading and many meetings and discussions, and produced an outline for our project which was iterated on throughout. We split the work into two subdomains, the data processing and the data collection. I led the former, though much was done through close collaboration. Together, these two subdomains form the core of our system architecture, shown below, that is designed to be paired with a sensor node, such as that developed by Allen Chafa, for field deployment.

![System Architecture](https://raw.githubusercontent.com/tristanjfmartin/GM2_Aqua_Solutions/main/www/System%20Architecture.png)

My early technical contributions involved running and analysing XGBoost training on the data we had pulled from the internet. This informed much of our later plan, as we realised that there was a big absence of high quality data designed for this use. Throughout the rest of the project I worked to design a labelling algorithm that converts community illness reports into risk scores, enabling ML methods to be trained on incoming signal data. Then I coded an XGBoost model that was ready to run on future data that follows this labelling logic, with a synthetic data placeholder. I included evaluation metrics in the code, including SHAP analysis, and exported the model to C via m2cgen for deployment and offline inference. The key technical element of the data collection domain which I contributed to was the migration of version one of our dashboard from SQLite to PostgreSQL via SQLAlchemy and then deploying via Railway.

In this report, I will evaluate each of the deliverables I have led and discuss the work that I think should follow. We have well documented the GitHub with the README.md file containing a breakdown, risk assessment and AI declaration, and each subfolder having its own markdown file to explain what work the folder contains. This element of the handover should make navigation easy and each part understandable in isolation.

## XGBoost Demo
[XGBoost notebook](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/Data/ML/Compressed%20Bootstrap/Compressed%20Boostrap%20Code.ipynb)
[Compressed C model](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/Data/ML/Compressed%20Bootstrap/water_quality_edge.c)

### Description

<img width="664" height="620" alt="image" src="https://github.com/user-attachments/assets/e7193cd4-152d-4921-a0c4-442cf9c7d0f8" />

XGBoost classifier trained on 500 synthetic sensor readings with 5 features (pH, turbidity, chlorine residual, UV, ORP), labelled using threshold rules as risk/safe with confidences reflecting label certainty. It currently runs 100 trees, with a max depth of 3 and a learning rate of 0.3. It is designed to retrain on substitution of field data in a pandas dataframe form which has been labelled using the labelling algorithm discussed below. Code to create evaluation metrics, including a confusion matrix, ROC/AUC and SHAP feature importance, was added and a C export of the model was carried out.

### Results
Classifier carries out near perfect classification on the synthetic test set. This is to be expected as XGBoost is capable of working out non-linear threshold rules and does not completely reflect its ability to cope with real data. However, other methods, such as logistic regression, do not have this capability and so perform poorly on even simple threshold rules. The evaluation metrics support interpretability for non-technical users, with a brief explanation of what they mean included in the notebook, and validate our choice of the ML model. Below the SHAP feature analysis is shown. This is the most important analysis as it explains which sensor readings are the most important proxies and can inform future sensor node iterations. 

![SHAP Feature Analysis](https://raw.githubusercontent.com/tristanjfmartin/GM2_Aqua_Solutions/main/www/SHAP.png)

The C export was successful via m2cgen but this final step proved particularly difficult due to version incompatibilities, a problem frequently faced with fast developing coding spaces. Attempts with micromlgen, emlearn and treelite all failed. Below is one tree (of 100), it can be easily understood as a simple if/else structure:

![C tree](https://raw.githubusercontent.com/tristanjfmartin/GM2_Aqua_Solutions/main/www/C%20tree.png)

### Next Steps
* Retrain on field data and evaluate performance. 
* Deploy to a real sensor node and ensure it runs smoothly. 
* Optimise model size, tree number and depth, and learning rate to find the optimum classification while remaining within the memory constraints of a suitable microcontroller.
* Add more features including time stamps, weather and seasonal variation. Some of our early XGBoost analysis indicated that more features makes a meaningful contribution to Model success.

## Labelling logic
[Labelling Logic](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/Data/Labelling/Labelling%20Logic.md)
### Design
![Labelling Logic](https://raw.githubusercontent.com/tristanjfmartin/GM2_Aqua_Solutions/main/www/Label%20Logic.png)
A 7-day rolling window was chosen to capture illness reports that could be plausibly linked to a contamination event. More recent reports are given a higher weight with a logarithmic decay and summed to provide a risk score. Discrete confidence tiers are used to convert this risk score into a label for the data in the window, chosen for transparency and ease of adjustment as the system matures. Unlabelled periods are treated as unknown, not safe. Full details are explained in the attached markdown file.
### Next Steps
* The logic requires implementation in Python and validated on a small lab-verified dataset before the project is scaled.
* Threshold values should be modified by analysing whether the model over- or under-predicts contamination. Potentially a continuous output may want to be explored and compared to the discrete binning method currently suggested.
* Work may want to be done into exploring symptom-illness relationships, weighting particular symptoms higher if they have a stronger relationship to water-borne diseases.

## Conclusion

The core system architecture had been designed and much of the groundwork has been laid. The next steps for Allen Chafa's team would be to build a sensor node capable of collecting the data we have recommended and integrate the ML model and labelling logic. A field trial would follow to collect and analyse real data and, combined with user feedback, this would inform many of the next steps discussed. Currently this solution is designed to to analyse borehole contamination through illness reports, assuming that noise from point-of-use recontamination and other illness causes is minimal enough for the ML method to remove. This is a key limitation and worth consideration in future work.
