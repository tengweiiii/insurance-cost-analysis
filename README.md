# insurance-cost-analysis
You have to perform data analytics on a medical insurance charges dataset. This is a filtered and modified version of the Medical Insurance Price Prediction (https://www.kaggle.com/datasets/harishkumardatalab/medical-insurance-price-prediction?resource=download) dataset, available under the CC0 1.0 Universal License (https://creativecommons.org/publicdomain/zero/1.0/legalcode) on the Kaggle (https://www.kaggle.com/) website.

## Objectives

- Load the insurance dataset into a Pandas DataFrame.
- Clean the data by identifying and handling blank or missing entries.
- Perform Exploratory Data Analysis (EDA) to understand the dataset and identify the attributes that have the greatest influence on insurance charges.
- Develop single variable and multi variable Linear Regression models for predicting the charges.
- Use Ridge regression to refine the performance of Linear regression models.

## Parameters

The parameters used in the dataset are:

1. **Age**  
   Age of the insured. Integer quantity.

2. **Gender**  
   Gender of the insured. This parameter has been mapped to numerical values as follows:

   | Gender | Assigned Value |
   |---|---:|
   | Female | 1 |
   | Male | 2 |

3. **BMI**  
   Body Mass Index of the insured. Float value quantity.

4. **No_of_Children**  
   Number of children the insured person has. Integer quantity.

5. **Smoker**  
   Whether the insured person is a smoker or non-smoker. This parameter has been mapped to numerical values as follows:

   | Smoker Status | Assigned Value |
   |---|---:|
   | Smoker | 1 |
   | Non-smoker | 2 |

6. **Region**  
   Which region of the USA the insured belongs to. This parameter has been mapped to numerical values as follows:

   | Region | Assigned Value |
   |---|---:|
   | Northwest | 1 |
   | Northeast | 2 |
   | Southwest | 3 |
   | Southeast | 4 |

7. **Charges**  
   Insurance charges in USD. Floating-point value quantity.
