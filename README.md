# CSYE7105 Parallel Machine Learning & AI – Final Project

## Overview
This repository contains the final project for **CSYE7105 Parallel Machine Learning & AI (Fall 2024)** at Northeastern University.  
The project focuses on analyzing and modeling the **U.S. Accidents Dataset** using parallel and distributed machine learning techniques. The work involves large-scale data processing, feature engineering, visualization, and training multiple machine learning models with performance analysis under parallel computing environments.

---

## Features
- **Data Analysis and Visualization**
  - Accident severity distribution by time and weather conditions
  - Correlation heatmap for feature selection
  - Feature importance analysis
- **Machine Learning Models**
  - Random Forest (RF)
  - Support Vector Machine (SVM)
- **Parallel Performance**
  - Speedup and efficiency analysis using Dask
  - SLURM job scheduling on HPC cluster
- **Deliverables**
  - Jupyter notebooks, Python scripts, SLURM submission scripts, and visualization outputs

---

## Repository Structure
```
final_project/
│
├── 1. data_loading/
│   ├── CSYE7105_Project.ipynb       # Data loading and preprocessing
│   ├── CSYE7105_Project.py          # Python version of preprocessing
│   ├── CSYE7105_Project.slurm       # SLURM script for HPC job submission
│   ├── Correlation_Heatmap.png      # Feature correlation heatmap
│   ├── Efficiency_Analysis.png      # Efficiency analysis graph
│   ├── Feature_Importance.png       # Feature importance visualization
│   ├── Severity_by_Hour.png         # Accident severity by hour
│   ├── Severity_Distribution.png    # Severity distribution histogram
│   ├── Speedup_Analysis.png         # Speedup analysis graph
│   ├── Top_Weather_Conditions_by_Severity.png # Weather impact on severity
│
├── 2. model_training/
│   ├── RF_model.ipynb               # Random Forest model training
│   ├── RF_model_2.ipynb             # Alternative RF model training
│   ├── RF_Model_updated.ipynb       # Updated Random Forest model
│   ├── SVM_model.ipynb              # Support Vector Machine training
```

---

## Technologies Used
- **Programming Language:** Python 3.10+
- **Libraries:** Dask, XGBoost, scikit-learn, pandas, matplotlib, seaborn
- **Environment:** Jupyter Notebook, SLURM HPC Cluster
- **Dataset:** [U.S. Accidents Dataset (Kaggle)](https://www.kaggle.com/sobhanmoosavi/us-accidents)

---

## Setup and Usage

### 1. Clone the repository
```bash
git clone https://github.com/Arthurccone123/CSYE7105-Parallel-ML-AI.git
cd CSYE7105-Parallel-ML-AI/final_project
```

### 2. Create virtual environment
```bash
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

*(You can manually install `dask`, `xgboost`, `scikit-learn`, `pandas`, `matplotlib`, etc.)*

### 3. Run Jupyter Notebooks
```bash
jupyter notebook
```
Open the notebooks under `1. data_loading` or `2. model_training` to explore preprocessing, visualization, and model training.

### 4. Run on HPC (SLURM)
Submit the job via SLURM:
```bash
sbatch CSYE7105_Project.slurm
```

---

## Results
Key outcomes from the project include:
- **Feature correlation heatmap** for input feature selection.
- **Random Forest vs SVM model performance comparison**.
- **Parallel efficiency and speedup** analysis using Dask.
- Visualizations of **accident severity by hour** and **weather conditions**.

Example visualizations:

![Correlation Heatmap](1.%20data_loading/Correlation_Heatmap.png)  
![Efficiency Analysis](1.%20data_loading/Efficiency_Analysis.png)  
![Speedup Analysis](1.%20data_loading/Speedup_Analysis.png)



---

## License
This project is for academic purposes only. Please do not use it for commercial applications without permission.
