# Heart Disease Prediction System

A machine learning web application that predicts whether a patient has heart disease based on clinical parameters. The project uses a **Gaussian Naive Bayes** classifier trained on `heart.csv`, includes exploratory data visualization code, and serves predictions through a **Flask** web interface[cite: 1, 2, 3].

## Project Structure

```text
├── Prediction with Visualization.py   # EDA plots, preprocessing, model training & evaluation
├── app.py                             # Flask web server for real-time predictions
├── model.pkl                          # Serialized GaussianNB model (scikit-learn 1.3.2)
├── heart.csv                          # Input dataset
└── templates/
    └── index1.html                    # Frontend HTML form (required by app.py)
```

## Features

* **Data Preprocessing:** Encodes categorical features (`Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, `ST_Slope`) using scikit-learn's `LabelEncoder`[cite: 1].
* **Exploratory Data Analysis (commented out in script):** Includes Matplotlib/Seaborn plots for target class distribution, chest pain type, age distribution, gender, resting ECG, and exercise-induced angina[cite: 1].
* **Model Training & Evaluation:** Splits data 80/20 (`random_state=4`), trains a `GaussianNB` classifier, and outputs Accuracy, Confusion Matrix, Precision, Recall, and F1 Score[cite: 1].
* **Web Deployment:** Loads the pre-trained `model.pkl` in Flask and returns a prediction via a `POST /predict` endpoint[cite: 2, 3].

## Input Features

The model expects the following **11 numerical/encoded features** in order:

| Feature | Description |
| :--- | :--- |
| `Age` | Patient's age |
| `Sex` | Encoded gender |
| `ChestPainType` | Encoded chest pain category (`typical angina`, `atypical angina`, `non-anginal pain`, `asymptomatic`) |
| `RestingBP` | Resting blood pressure |
| `Cholesterol` | Serum cholesterol |
| `FastingBS` | Fasting blood sugar |
| `RestingECG` | Encoded resting ECG result (`Left ventricular hypertrophy`, `ST Elevation Myocardial Infarction.`, `Normal`) |
| `MaxHR` | Maximum heart rate achieved |
| `ExerciseAngina` | Encoded exercise-induced angina (`No`, `Yes`) |
| `Oldpeak` | ST depression value |
| `ST_Slope` | Encoded slope of the peak exercise ST segment |

## Tech Stack

* **Backend:** Python, Flask[cite: 2]
* **Machine Learning:** scikit-learn (`GaussianNB`, `LabelEncoder`, `train_test_split`, evaluation metrics)[cite: 1]
* **Data Processing & Visualization:** NumPy, Pandas, Matplotlib, Seaborn[cite: 1, 2]
* **Serialization:** Pickle[cite: 2]

## Getting Started

### 1. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn==1.3.2 flask
```

*(Note: `model.pkl` was serialized with `scikit-learn 1.3.2`[cite: 3]. Using the same version avoids compatibility warnings.)*

### 2. Run Model Training & Evaluation

To inspect preprocessing, train the model, view metrics, and run a sample prediction:

```bash
python "Prediction with Visualization.py"
```

*(Tip: Uncomment the visualization blocks in `Prediction with Visualization.py` if you want to display the charts[cite: 1].)*

### 3. Run the Flask Web App

Ensure `model.pkl` is in the root directory and `index1.html` is placed inside a `templates/` folder, then start the server:

```bash
python app.py
```

By default, Flask runs locally at `http://127.0.0.1:5000/`[cite: 2].

## Usage

1. Open `http://127.0.0.1:5000/` in your browser.
2. Enter the 11 clinical values into the form (ensure categorical inputs match the label-encoded integers used during training[cite: 1, 2]).
3. Submit the form to send a `POST` request to `/predict`[cite: 2].
4. The app displays one of two results:
   * `Result - The Patient Have Heart Disease,please consult the Doctor`[cite: 2]
   * `Result - The Patient Normal`[cite: 2]

## Notes

* `Prediction with Visualization.py` does not currently include the `pickle.dump(...)` step to regenerate `model.pkl`—the pre-trained model is already saved in the repository[cite: 1, 3].
* `app.py` expects `templates/index1.html`, which should be added to the repo if not already present[cite: 2].
* This project is intended for educational and demonstration purposes only, not as a substitute for medical diagnosis.
