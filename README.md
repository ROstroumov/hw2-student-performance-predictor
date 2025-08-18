# 🎓 Student Performance Predictor

This project is a **Flask web application** that uses a trained machine learning model to predict student performance based on several academic and demographic input features. It is designed as part of a data science course final project to demonstrate deployment, modeling, and frontend/backend integration.

---

## 🚀 Live App

👉 [Heroku App Link](https://student-perf-pred-v10.herokuapp.com/)

> Enter student details on the web form to see the predicted performance category.

---

## 📁 Project Structure

```
student-performance-predictor/
│
├── app.py               # Flask web server
├── train.py             # Training script for the ML model
├── model/               # Trained model .pkl file
├── data/                # CSV dataset used for training
├── templates/           # HTML templates (form + result)
├── requirements.txt     # Python dependencies
├── Procfile             # Heroku web process declaration
├── runtime.txt          # Python version for Heroku
├── .gitignore           # Ignored files/folders
└── .github/workflows/   # GitHub Actions CI/CD workflow
```

---

## 📊 Model Details

- **Algorithm:** Random Forest Classifier
- **Features:** Study time, absences, failures, etc.
- **Target:** Student final performance category
- **Tools Used:** Scikit-learn, Pandas, NumPy, Flask, Gunicorn

---

## 🧪 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/ROstroumov/hw2-student-performance-predictor.git
cd hw2-student-performance-predictor
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate     # On Windows: venv\Scripts\activate
```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

### 4. Train Model

```bash
python train.py
```

### 5. Run Flask App

```bash
python app.py
```

Then open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

---

## 🌐 Deployment

This project is deployed on **Heroku** using:

- `Procfile` for dyno configuration
- `gunicorn` as the web server
- GitHub Actions (CI/CD workflow under `.github/workflows/`)

---

## 👤 Author

**Roman Ostroumov**  
MSc Data Science – National University  
GitHub: [ROstroumov](https://github.com/ROstroumov)

---

## 📌 License

This project is for academic demonstration purposes only.