# Hospital Stay and Readmission Prediction

## Project Overview
This project uses machine learning to predict hospital stay duration and patient readmission using the Diabetes 130-US Hospitals dataset.

## Dataset
- Dataset: Diabetes 130-US Hospitals for Years 1999–2008
- Source: UCI Machine Learning Repository
- File: `diabetic_data.csv`

The dataset contains 101,766 patient records and 50 columns.

## Machine Learning Models

### 1. Linear Regression
Used to predict the number of days a patient stays in the hospital.

### 2. Logistic Regression
Used to predict the readmission category (0 or 1).

**Note:** The original dataset records readmission within 30 days, not specifically within 7 days. Following the mentor's instruction, the `<30` category was used as the positive class for this assignment.

## Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run
1. Install the required libraries.
2. Place `diabetic_data.csv` in the project folder.
3. Open the Jupyter Notebook.
4. Run all cells from beginning to end.

## Files
- `Hospital_Stay_Readmission_Prediction.ipynb` – Notebook containing code, outputs, visualizations and explanations.
- `README.md` – Project documentation.
- `requirements.txt` – Required Python libraries.