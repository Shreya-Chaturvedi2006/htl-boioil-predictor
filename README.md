# htl-boioil-predictor
ML model to predict optimum HTL conditions for bio-oil extraction from algae 
#HTL Bio-oil Yeild Predictor 
##What This Project Does
Predicts optimum temperatre and holding time
for Hydrothermal Liquefication of algae to 
maximize bio-oil yeild using Machine learning.

##Dataset
2441 experiments from 171 published papers
Source:Haarlemmer et al. 2024

##Model
Randomforestregressor
R2 Score:0.502
MAE:7.063%

##How to Use 
Run htl_predictor(proteins,lipids,carbs,ash,drymatter)
with your algae composition values.

##Key Finding
lipid content is the most important predictor
 of bio oil yeild - confirmed by ML feature importance.

##Output
Optimum Temperature(C)
Optimum Holding Time (minutes)
Predicted Bio-oil Yeild (%)
