# 🏢 Absenteeism Analysis & Prediction  

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)  
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-orange?logo=pandas)  
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-green?logo=scikit-learn)  
![Tableau](https://img.shields.io/badge/Tableau-Visualization-purple?logo=tableau)  

## 📌 Project Overview  
Employee absenteeism is a major challenge for organizations, leading to reduced productivity and increased costs.  
This project leverages **Machine Learning (ML)** and **Data Visualization** to:  
- 🔮 **Predict absenteeism** likelihood of employees.  
- 📊 **Analyze absenteeism patterns** using a Tableau dashboard.  

---

## ⚡ Features  
✅ Custom scaler for feature standardization  
✅ ML model for absenteeism prediction  
✅ Pre-trained model & scaler included  
✅ Tableau dashboard for interactive visualization  

---

## 🛠️ Tech Stack  
- 🐍 **Python (NumPy, Pandas, Pickle, Scikit-learn)** – Data preprocessing & ML model  
- 📉 **Tableau** – Visualization of absenteeism insights  
- 📂 **Git** – Version control  

---

## 🚀 Installation & Usage  

### 1️⃣ Clone the Repository  
```bash
git clone https://github.com/your-username/absenteeism_analysis.git
cd absenteeism_analysis/absenteeism_analysis
```

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Run the Prediction Module
```python
from absenteeism_module import absenteeism_model

# Initialize with saved model & scaler
model = absenteeism_model(model_file='model', scaler_file='scaler')

# Load new dataset
import pandas as pd
data = pd.read_csv("new_data.csv")

# Predict absenteeism
predictions = model.predicted_outputs(data)
print(predictions)
```

### 4️⃣ View Results in Tableau
1. Open tableau presentation.twb in Tableau.

2. Connect to the predictions dataset.

3. Explore absenteeism trends visually.

## 🔄 Workflow / Process Flow

flowchart LR

    A[📂 Employee Data] --> B[🧹 Preprocessing & Scaling]
    B --> C[🤖 ML Model Prediction]
    C --> D[📊 Tableau Dashboard]
    D --> E[📈 Insights & Decisions]
