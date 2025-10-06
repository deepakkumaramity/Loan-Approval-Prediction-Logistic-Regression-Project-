# Loan Approval Prediction Project

## Objective

The purpose of this project is to predict whether a loan application should be approved or rejected using machine learning. By analyzing applicant data such as income, credit score, and requested loan amount, the model helps automate and standardize the loan approval process.

## Dataset

The dataset contains the following columns:
- **ApplicantIncome:** Income of the applicant.
- **CreditScore:** Credit score of the applicant.
- **LoanAmount:** Amount of loan requested.
- **LoanApproved:** Target variable (1 for approved, 0 for rejected).

Sample data:
| ApplicantIncome | CreditScore | LoanAmount | LoanApproved |
|-----------------|------------|------------|--------------|
| 30000           | 600        | 100000     | 0            |
| 50000           | 700        | 150000     | 1            |
| ...             | ...        | ...        | ...          |

## Workflow

1. **Data Preparation:**  
   Organize data in a pandas DataFrame.

2. **Feature Selection:**  
   Use ApplicantIncome, CreditScore, and LoanAmount as features; LoanApproved as the target.

3. **Train-Test Split:**  
   Split data into training (70%) and testing (30%) sets.

4. **Model Training:**  
   Train a logistic regression model on the training data.

5. **Model Evaluation:**  
   Evaluate the model using accuracy score and classification report.

6. **New Prediction:**  
   Input new applicant details to predict loan approval.

## Sample Output

- **Accuracy:** Displays the percentage of correct predictions.
- **Classification Report:** Shows precision, recall, and f1-score for both classes.
- **New Applicant Prediction:**  
  For example, for ApplicantIncome=75000, CreditScore=780, LoanAmount=220000, the model predicts "Approved ✅" or "Rejected ❌".

## Benefits

- **Automation:** Reduces manual effort for loan approval.
- **Consistency:** Ensures decisions are data-driven.
- **Scalability:** Can be trained on larger datasets for improved performance.

---

Feel free to extend the project by adding more features, trying different models, or integrating with real-world data.