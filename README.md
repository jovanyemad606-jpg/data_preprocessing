# Data Preprocessing

A practice project on data cleaning and exploratory data analysis using Python, on synthetic employee data generated inside the notebook.

## Steps
1. Generate sample data with missing values, duplicates and outliers
2. Remove duplicate rows
3. Fill missing salaries with the median and drop rows with no department
4. Remove impossible ages and salary outliers (Z-score > 3)
5. Explore summary statistics and a correlation heatmap

## Results
- The data went from 205 rows to 195 after cleaning.
- Salary is strongly correlated with experience and age (about 0.9).
- Age and experience are almost perfectly correlated (about 0.99), as expected from how the data was generated.

## Tools
Python, Pandas, NumPy, SciPy, Matplotlib, Seaborn, Jupyter Notebook

## How to run
```bash
pip install pandas numpy scipy matplotlib seaborn notebook
```
Then open `preprocessing.ipynb` and run all cells. No external dataset is needed.

## Author
**Jovany Emad**
[GitHub](https://github.com/jovanyemad606-jpg) · [LinkedIn](https://linkedin.com/in/jovany-emad-6538b03b2)
