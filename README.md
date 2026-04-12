# Breast Cancer Detection Pipeline & Dashboard

This project is a comprehensive Machine Learning and Deep Learning pipeline for breast cancer detection using the Wisconsin Breast Cancer Dataset. It features classical machine learning algorithms, deep neural networks, and a Streamlit dashboard to visualize model performance, exploratory data analysis, and feature explainability.

## Features
- **Classical ML Tournament**: Comparing SVM, Random Forest, Gradient Boosting, Logistic Regression, and KNN.
- **Deep Learning**: Keras-based Neural Network classification.
- **Hyperparameter Optimization**: SVM GridSearch for the best hyperparameters.
- **Explainability**: Random Forest feature importance and correlation analysis.
- **Interactive Dashboard**: Streamlit web app showcasing an ML leaderboard, data distributions, and correlation heatmaps.

## Project Structure
- `app.py`: Streamlit dashboard visualizing the project's output.
- `src/enhanced_pipeline.py`: Code to train models, generate metrics, run GridSearch, and save artifacts.
- `artifacts/`: Directory for output images and CSV reports generated after running the pipeline.

## Setup & Installation

1. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

2. Install the necessary dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the ML Pipeline to generate artifacts:
   ```bash
   python src/enhanced_pipeline.py
   ```

4. Launch the Dashboard:
   ```bash
   streamlit run app.py
   ```
