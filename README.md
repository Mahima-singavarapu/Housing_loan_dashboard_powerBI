Project Title: Housing Loan Dashboard (Credit Risk Analysis)

Overview: 
A housing Finance company deals all home loans, when a customer applies for a home loan the company validates the customer's eligibility for a loan. 
The dataset consists of the following details of the customers:
Loan_ID: Unique Loan ID 
Gender: Male/ Female 
Married Applicant: married (Y/N) 
Dependents: Number of dependents 
Education: Applicant Education (Graduate/ Under Graduate)
 Self_Employed: Self-employed (Y/N) 
ApplicantIncome: Applicant income 
CoapplicantIncome: Coapplicant income 
LoanAmount: Loan amount in thousands 
Loan_Amount_Term: Term of a loan in months 
Credit_History: credit history meets guidelines 
Property_Area: Urban/ Semi-Urban/ Rural 
Loan_Status Loan approved (Y/N)

Contents:
This repo has a readme file, a Jupyter notebook credit_risk.iypnb and a powerBI dashboard as pdf with the name housing_loan_dash.pdf

Data Source:
The data I'm using for credit risk analysis is the loan eligible dataset from Kaggle:https://www.kaggle.com/datasets/vikasukani/loan-eligible-dataset

EDA:
The dataset has 614 rows and 13 columns
There are a few nulls in columns
Gender 13 
Married 2 
Dependents 13 
Self_Employed 31 
Loan_Amount_Term 14 
Credit_History 49 
Let’s set the value of categorical null values to "unknown" for gender, self employed, Married
Let’s remove the rows which have null values for loanamount because it is one of the important metrics of our analysis and having null values for this might negatively impact our analysis.
Let’s do the same for Loan_Amount_Term because without this we cannot calculate a few essential metrics.
For the credit history and dependents columns I am making the null values to 0.
Now the dataset is ready without any null values lets proceed with further analysis. The new dataset has 356 rows and 12 columns

Features:
The main aim is to help the housing finance company understand who gets approved or rejected, identify risky customer segments and see how credit history, income and loan size affect loan approval.
The total applications we've analysed are 578, out of these the Approved loans are 403 and the rejected loans are 175 which can be seen in the card visuals.
Looks like the people with credit_history = 1 are given more preference over the people with credit_history = 0.
The housing loans in the semiurban area are higher than the Urban and the rural property areas.
The approval rate percent of the Unknown are higher than the self employed and the non self employed individuals.
The graduates seem to get loans approved higher compared to the non graduate individuals.

