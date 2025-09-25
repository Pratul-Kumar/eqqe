# House Price Prediction Model

This project is a machine learning-based web application for predicting house prices and recommending similar properties. It includes both a Flask web app and a Streamlit notebook for interactive use.

## Features
- Predict house prices based on user input features
- Recommend similar properties
- Interactive web interface using Flask
- Streamlit notebook for data exploration and model evaluation
- Data preprocessing, model training, and evaluation

## Project Structure
```
Price_Prediction_model/
│   app.py                  # Main Flask application
│   new.ipynb               # Streamlit notebook for interactive prediction
│   city_locality.npy       # Numpy file with city and locality data
│   Dragon.joblib           # Pre-trained model file
│   Price_predictor.ipynb   # Additional notebook
│
├── artifact/               # Raw and processed datasets
│   └── Dataset.csv
├── artifacts/              # Model artifacts and processed data
│   ├── data_preprocessed_recommend.csv
│   ├── model_rent.pkl
│   ├── model.pkl
│   ├── preprocessor.pkl
│   ├── processed_data.csv
│   ├── recommend_data.csv
│   └── testing.py
├── logs/                   # Log files
├── NOTEBOOK/               # Additional notebooks and data
├── src/                    # Source code
│   ├── __init__.py
│   ├── exception.py
│   ├── logger.py
│   ├── utils.py
│   ├── component/
│   ├── pipeline/
│   └── recommender/
├── static/                 # Static files (CSS, images)
├── templates/              # HTML templates
│   ├── home.html
│   ├── index.html
│   └── testing.html
```

## Requirements
These are the essential libraries and tools needed to run the project. Each package serves a specific purpose:
- **Python 3.7+**: The programming language used for all scripts and notebooks.
- **Flask**: For building the web application and API endpoints.
- **Streamlit**: For creating interactive data science dashboards and notebooks.
- **scikit-learn**: For machine learning algorithms, model training, and evaluation.
- **pandas**: For data manipulation and analysis.
- **numpy**: For numerical operations and array handling.
- **joblib**: For saving and loading machine learning models efficiently.
- **dill**: For advanced serialization of Python objects.
- **requests**: For making HTTP requests, such as web scraping or API calls.
- **beautifulsoup4**: For parsing and extracting data from HTML and web pages.
- **xgboost**: For advanced gradient boosting machine learning models.
- **catboost**: For efficient gradient boosting on categorical features.

Install all dependencies with:
```
pip install -r requirements.txt
```

## How to Run

### 1. Flask Web Application
1. Open a terminal in the project directory.
2. Run:
   ```
   python app.py
   ```
3. Open your browser and go to [http://localhost:5000](http://localhost:5000)

### 2. Streamlit Notebook
1. Open a terminal in the project directory.
2. Run:
   ```
   streamlit run new.ipynb
   ```
3. Interact with the model in your browser.

## Data
- Place your dataset (e.g., `house_data.csv`) in the project directory or update the notebook to point to your data file.

## Customization
- Update the `src/` directory to modify data processing, model training, or add new features.
- Edit HTML templates in `templates/` for UI changes.

## Logging
- Logs are stored in the `logs/` directory for debugging and monitoring.

## License
This project is for educational purposes. Please check individual file headers for more details.
