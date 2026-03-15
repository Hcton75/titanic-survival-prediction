# 🚢 Titanic Survival Prediction

![Python](https://img.shields.io/badge/Python-3.13-blue?style=flat-square&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-orange?style=flat-square)
![Accuracy](https://img.shields.io/badge/Accuracy-78.7%25-success?style=flat-square)

## 📊 Project Overview

My first machine learning project! Built a Decision Tree classifier to predict passenger survival on the Titanic with **78.7% accuracy**.

**Completion Date:** March 13, 2026 | **Time Spent:** 4 hours

---

## 🎯 Objectives

- Build my first ML model from scratch
- Learn scikit-learn fundamentals
- Master feature encoding techniques
- Achieve 75%+ accuracy

---

## 📁 Dataset

- **Source:** Kaggle Titanic Competition
- **Size:** 891 passengers
- **Features:** Pclass, Sex, Age, SibSp, Parch, Fare, Embarked
- **Target:** Survived (0 = No, 1 = Yes)

---

## 🔧 Technologies Used
```python
pandas | numpy | scikit-learn | matplotlib | seaborn
DecisionTreeClassifier | OneHotEncoder | StandardScaler
```

---

## 🎨 Feature Engineering

### Features Created:
- **Family:** Combined SibSp + Parch
- **Encoded:** Sex and Embarked using OneHotEncoder
- **Scaled:** Numerical features using StandardScaler

### Data Cleaning:
- Handled missing Age values (median imputation)
- Handled missing Embarked values (mode imputation)
- Dropped: PassengerId, Ticket, Name, Cabin

---

## 🤖 Model Performance

**Accuracy:** 78.7%

**Confusion Matrix:**
```
[[85  20]   ← Predicted Deaths
 [18  56]]  ← Predicted Survivors
```

**Classification Report:**
- **Precision:** 0.79
- **Recall:** 0.79
- **F1-Score:** 0.79

---

## 💡 Key Insights

1. **Sex matters:** Female passengers had higher survival rates
2. **Class matters:** First class had better survival odds
3. **Age matters:** Children had priority in lifeboats
4. **Family size:** Traveling with family affected survival

---

## 🎓 What I Learned

- **Feature Encoding:** OneHotEncoder for categorical variables
- **Feature Scaling:** StandardScaler for numerical features
- **Train/Test Split:** Proper validation methodology
- **Model Evaluation:** Accuracy, confusion matrix, classification report
---

## 🚀 Future Improvements

- [ ] Try Random Forest classifier
- [ ] Extract Title from Name feature
- [ ] Create Age groups
- [ ] Add cross-validation
- [ ] Hyperparameter tuning

---

## 📊 Project Structure
```
titanic-survival-prediction/
├── README.md
├── titanic_ml.ipynb
└── train.csv (download from Kaggle)
```

---

## 🏃 How to Run
```bash
# Clone repository
git clone https://github.com/Hcton75/titanic-survival-prediction.git

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Run notebook
jupyter notebook titanic_ml.ipynb
```

---

## 👤 Author

**Jeremy Koome**
- Email: jeremykoome475@gmail.com
- GitHub: [@Hcton75](https://github.com/Hcton75)
- Location: Nairobi, Kenya

---

## 🎊 Milestone Achievement

✅ My first machine learning model!  
✅ Exceeded 75% accuracy target!  
✅ Completed in Week 1 of my data science journey!

**Part of my 18-month journey to become a top 1% data scientist** 🚀
