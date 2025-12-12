# Titanic Survival Prediction

# Introduction
##In this project we are going to build a supervised learning model to predict a passenger survived to the Titanic disaster based on demographic and travel related features

## Project type: Binary Classification
## Target variable: Survived (0 = did not survived, 1 = survived)

## On this project we will have:
## - Data Loading
## - Exploratory Data Analysis (EDA)
## - Data Cleaning and processing
## - Feature analysis 
## - Model building and training
## - Model evaluation and comparission
## - Conclussion


## Discussion & Conclusion

### Best Model

So base on the model results based on Accuracy, Precission, Recall, ROC_AUC

For Logistic Regression model we got:
    Logistic Regression Accuracy: 0.8
        
For Random Forest we got:
    Random Forest Accuracy: 0.8
        


So we only analyse the Accuracy we can determine both models has the same accuracy, so it there is not a better model than the other, we can use both
But if we add ROC_AUC to the analysis, The ROC curves indicate that Logistic Regression performs better than Random Forest in predicting passenger survival. The Logistic Regression model achieves an AUC of 0.646, suggesting moderately useful discriminatory ability. In contrast, the Random Forest model achieves an AUC of 0.524, which is close to random guessing. This implies that Random Forest was unable to learn meaningful patterns from the dataset, likely due to the small dataset size and limited predictive signal in the synthetic features. Overall, Logistic Regression is the preferred model for this dataset, although both models leave significant room for improvement.
        
## Important Features

Discuss which features were most important:
So based on the graphic showing the top 10 features  we can determine that Age and Fare are features important do determine of the person survived or not


Limitations

- Small dataset
- Many missing values in `Cabin`
- Historical, specific context, limited generalization