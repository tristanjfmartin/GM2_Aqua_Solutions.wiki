# Individual Report
## Aidan O'Donnell (ao565)

## Introduction

In week 1 we were faced with an expansive research domain; the ambition to provide safe water for all is not new, and has been approached from many angles. Our initial focus was to try and break the problem down and identify where existing approaches fell short. This was done jointly through much reading and many meetings and discussions, and produced an outline for our project which was iterated on throughout. We split the work into two subdomains, the data processing and the data collection. I led the former, though much was done through close collaboration. Together, these two subdomains form the core of our system architecture that is designed to be paired with a sensor node, such as that developed by Allen Chafa, for field deployment.

My early technical contributions involved running and analysing XGBoost training on the data we found. This informed much of our later plan, as we realised that there was a big absence of high quality data designed for this use. Throughout the rest of the project I worked to design a labelling algorithm that converts community illness reports into risk scores, enabling ML methods to be trained on incoming signal data. Then I produced an XGBoost model that was ready to run on future data that follows this labelling logic, with a synthetic data placeholder. I included evaluation metrics in the code, including SHAP analysis, and exported the model to C via m2cgen for deployment and offline inference.

In this report, I will evaluate each of the deliverables I have led and discuss how the work that I think should follow. The github is well documented with the README.md file explaining the break down and each folder and subfolder having its own markdown file to explain what work the file contains, so navigation should not be challenging.

## XGBoost Demo - [XGBoost notebook](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/Data/ML/Compressed%20Bootstrap/Compressed%20Boostrap%20Code.ipynb)

### Description
### Success
### Next Steps

## Labelling logic
### Description
### Success
### Next Steps

