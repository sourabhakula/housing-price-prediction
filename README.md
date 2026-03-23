# Housing Price Prediction

open Housing_Price_Prediction_Full_Report.pdf for the full analysis or 
ExecutiveBrief_Housing_Price_Prediction.pdf for the short version.

Built a linear regression model to predict residential sale prices using five 
physical property features from the Ames Iowa housing dataset. 1,460 transactions 
from the Kaggle Housing Prices competition. R2 of 0.79, RMSE of $40,051.

The interesting finding was not the overall numbers. It was what happened when 
I split the dataset at the median price of $163,000.

Above $163K the model works. R2 of 0.66, reasonable predictions, defensible 
for deployment. Below $163K the model falls apart completely. R2 of negative 
0.08, which means it performs worse than just predicting the average every time.

That is not a modeling failure. Affordable homes in this dataset are priced 
primarily on location factors like school districts, neighborhood quality and 
walkability. None of those are in the dataset. High value homes are more 
predictable because luxury buyers pay premiums directly tied to physical features 
like square footage and finish quality, which is exactly what the model measures.

The five features the model uses are overall quality rating which correlates 
at 0.79 with price, above ground living area in square feet at 0.71, garage 
car capacity at 0.64, total basement square footage at 0.61, and full bathrooms 
at 0.56.

The deployment recommendation is to use the model for properties above $163K 
only. For affordable properties flag for manual review using neighborhood 
comparables and local market knowledge. Deploying a model with negative R2 
on a segment causes real harm if someone is using it to make actual pricing 
decisions.

dataset: Kaggle Housing Prices Competition
original research: De Cock, Dean. Ames Iowa: Alternative to the Boston Housing 
Data. Journal of Statistics Education, 2011.
tools: Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook
