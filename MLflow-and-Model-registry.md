# MLflow

The whole ML lifecycle of the project can be handled using MLflow, similar to conda environment.

- Open source with any ML libraries, platforms

## 1. Components of ML flow

- Lifecycle of DS Projects
    1. Data Preparation
    2. EDA
    3. Feature Engineering 
    4. Model training
    5. Model evaluation and validation
    6. Deployment (GCP, AWS, Azure)
    7. Monitoring (data drift : need for re-training)

## 2. Why ML flow

- Data Scientist leverages MLflow for : experiment tracking and hypothesis testing.
    - This includes the version control for easier extraction
- Code structuring
- Helpful for model packaging and dependencies management
- Evaluating hyper parameter tuning.
    - Allows the visualization of the model performances.
    - Allows comparison of models too.
- Even LLM’s can be evaluated with different prompts.

## 3. Who uses ML Flow

- Data scientist, ML Engineer.

## 4. Use cases of MLflow

- Experiment tracking : each parameters and artifacts can be tracked.
- Model selection and deployment.
- Model performance monitoring.

## ML Flow Tracking server

- In the terminal after activating the needed environment,
    
    ```markdown
    	mlflow ui
    ```
    

Where the information for the MLflow ui is taken from ? The information is taken from the local folder only, all the information of the experiments, artifacts, parameters etc. are stored in the folder called “mlruns”. This folder contains the all the details shown in the MLflow UI. This folder can also be set in within the remote server on the cloud.

The calling of MLflow UI in the command prompt automatically creates the experiments and its artifacts storage structure, so that it can easily fetch in the UI.

here we can load the save model from directory and reuse it again.

```python
# starting the mlflow exeperiment
mlflow.set_tracking_uri(uri = "http://127.0.0.1:5000")  # setting the mlflow with local host
mlflow.set_experiment("DemoExperimentTracking1") # setting the experiment name

# In the terminal, ensure the MLFLOW UI is running, otherwise it could throw error

with mlflow.start_run():  # start logging the parameters or metrics needed
    
    # tracking all the experiments of randaom forest with grid search
    grid_search = hyperParameterTuning(x_train,y_train,params_grid)

    # fetch the best model
    bestModel = grid_search.best_estimator_

    # evaluate the best model
    y_pred = bestModel.predict(x_test)
    mse = mean_squared_error(y_test,y_pred)

    # track best best params and metrics
    mlflow.log_param("best_n_estimators",grid_search.best_params_['n_estimators'])
    mlflow.log_param("best_max_depth",grid_search.best_params_['max_depth'])
    mlflow.log_param("best_min_samples_split",grid_search.best_params_['min_samples_split'])
    mlflow.log_param("best_min_samples_leaf",grid_search.best_params_['min_samples_leaf'])

    # log best metrics
    mlflow.log_metric("Neg_root_mean_square",mse)

    tracking_url_type_store = urlparse(mlflow.get_tracking_uri()).scheme

    if tracking_url_type_store != 'file':
        mlflow.sklearn.log_model(bestModel,"model", registered_model_name="Best RandomForest Model")
    else:
        mlflow.sklearn.log_model(bestModel,"model", signature = signature)
    
    print(f"Best hyperparamters: {grid_search.best_params_}")
    print(f"Best MSE : {mse}")

```

<aside>
💡

Setting the **mlflow_tracking_uri:** is significant because, this will allow us to acts as server, rather than file. Which means any use can fetch in the future as they are present in form of server.

</aside>

```python

model_uri = model_info.model_uri

## saving the model as a python function so that we can re-use it
*loaded_model = mlflow.pyfunc.load_model(model_uri)*
predictions = loaded_model(X_test)

# view the test predictions and actuals 
# loading columns of x_test
iris_columns = datasets.load_iris().feature_names
result = pd.DataFrame(X_test, columns = iris_columns)
result["pred_val"]= predictions
result["act_val"] = y_test
print(result)
```

## Model registry

this acts as store for all the models, so that we can fetch them when needed with version controls and tags for easy fetch ability.

```python
# for easy fetch 

import mlflow.sklearn

model_name = 
model_version = 
model_uri = f"models:/{model_name}/{model_version}"

model = mlflow.sklearn.load_model(model_uri)
model
```