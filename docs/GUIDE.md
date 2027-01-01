# Guide: How the Code Works

This document describes the inner workings of the Predict_the_Flower repository, detailing its main modules, functions, configuration, inputs, and outputs.

## Main Modules and Functions

### `train.py`
- **Purpose:** Loads the Iris dataset, trains a Random Forest classifier, and serializes the model bundle.
- **Functions:**
  - `main()`: Loads data via `load_iris()`, splits it into training and testing sets, fits a `RandomForestClassifier` with 200 estimators, and saves a dictionary containing the estimator, target names, and feature names to `predictor/model/iris_rf.joblib` using `joblib`.

### `predictor/services.py`
- **Purpose:** Manages model loading and inference execution.
- **Functions:**
  - `get_model_bundle()`: Loads and caches the model bundle from `predictor/model/iris_rf.joblib` in memory.
  - `predict_iris(features)`: Takes a list or array of numerical features, runs prediction probabilities through the classifier, and returns a dictionary containing the predicted class index, class name, and class probabilities.

### `predictor/forms.py`
- **Purpose:** Defines form structures for user input.
- **Classes:**
  - `IrisForm`: A Django form capturing four floating-point inputs: `sepal_length`, `sepal_width`, `petal_length`, and `petal_width` with minimum value validation set to 0.

### `predictor/views.py`
- **Purpose:** Handles HTTP requests and renders responses or JSON outputs.
- **Functions:**
  - `home(request)`: Renders the prediction form template with an empty `IrisForm` instance.
  - `predict_view(request)`: Processes POST requests from the web interface, validates form data, invokes `predict_iris()`, and re-renders the template with the prediction results.
  - `predict_api(request)`: Accepts JSON or POST payloads via API, validates the presence and numerical format of required keys, and returns a JSON response with prediction data or error details.

### `mlapp/settings.py`
- **Purpose:** Core Django configuration file defining installed apps, database settings (`db.sqlite3`), middleware, template directories, and allowed hosts.

## Configuration

- **Settings:** Defined in `mlapp/settings.py`.
- **Database:** Uses SQLite (`db.sqlite3`) configured via Django's database settings.
- **Model Path:** Hardcoded relative path pointing to `predictor/model/iris_rf.joblib`.

## Inputs and Outputs

### Inputs
- **Web Form / API Payload:** Requires four numerical parameters:
  - `sepal_length` (float)
  - `sepal_width` (float)
  - `petal_length` (float)
  - `petal_width` (float)

### Outputs
- **Web Interface:** Renders an HTML page (`templates/predictor/predict_form.html`) showing the form alongside the predicted class name and calculated class probabilities.
- **API (`/api/predict/`):** Returns a JSON object containing:
  - `class_index` (integer)
  - `class_name` (string)
  - `probabillities` (dictionary mapping class names to float probabilities)
