# 🌸 PI-Shaped Learning — MLOps Assignment  
**By:** Akanksha Singh  

---

## 🎯 Objective  
To build and deploy a machine learning model as a **RESTful API** using **Flask** and **Docker**.  
The application serves predictions from a trained **Scikit-learn** model on the **Iris Flower Dataset**.

---

## 📘 Dataset: Iris Flower Dataset  
The Iris dataset contains **150 samples** of iris flowers with **4 features**:  
- sepal length  
- sepal width  
- petal length  
- petal width  

and **3 target classes**: *Setosa*, *Versicolor*, *Virginica*.

---

## 🧩 Project Structure
````
pi-shaped-mlops-AkankshaSingh/
│
├── app.py                  # Flask REST API — serves model predictions
├── train_model.py          # Script to load data, train, and save model
├── requirements.txt        # Python dependencies for the project
├── Dockerfile              # Docker configuration for containerization
├── model_artifacts/        # Folder containing model and preprocessing files
│   ├── model.pkl           # Trained ML model (Logistic Regression)
│   └── scaler.pkl          # Scaler used for feature normalization
└── README.md               # Complete project documentation

````

## ⚙️ Setup Instructions

### Clone the Repository
````
Using git clone "path"
cd pi-shaped-mlops-AkankshaSingh
````

### Create a Virtual Environment
````
python3 -m venv .venv
source .venv/bin/activate
````

### Install Dependencies
````
pip install -r requirements.txt
````

### ️Train the Model
````
python train_model.py
````

This generates the trained model files:
- model_artifacts/model.pkl
- model_artifacts/scaler.pkl


### 🚀 Run Flask App Locally
````
python app.py
````

Now the app runs at:
👉 http://127.0.0.1:5000

### 🐳 Docker Instructions
1. Build Docker Image
````
docker build -t iris-api .
````
2. Run Docker Container
````
docker run -p 5000:5000 iris-api
````

3. Verify
````
Flask will be running inside the container at
http://127.0.0.1:5000
````

### 🌐 API Endpoints
````
Endpoint	    Method	          Description
/               GET	              Returns API information
/health      	GET               Returns health status
/predict        POST              Accepts feature data & returns prediction     
````

### 🔹 Example Request

- POST /predict
````
{
  "features": [5.1, 3.5, 1.4, 0.2]
}
````

- Response
````
{
  "prediction": "setosa"
}
````
### 🧠 Core Concept Questions & Answers
1. What is the difference between model training and model deployment?
- Model training: Building and fitting a machine learning model using data.
- Model deployment: Integrating the trained model into a production system (like an API) so it can make predictions on new data.

2. Why do we save trained models using joblib or pickle?
- They serialize Python objects (like ML models) so we don’t need to retrain every time.
- joblib is optimized for large NumPy arrays, commonly used in ML.

3. What are the advantages of serving ML models through REST APIs?
- Platform-independent
- Easy integration with web, mobile, or backend systems
- Scalable and reusable prediction service

4. Explain the purpose of each HTTP method (GET, POST) used in your API.
- GET → Retrieve information (like health check or API info).
- POST → Send data to the server (used for predictions).

5. What is Docker, and why is containerization important for ML deployment?
- Docker packages code, dependencies, and environment together into a container, ensuring consistent behavior across different systems.

6. How does Docker ensure consistency across different environments?
- It uses container images with all dependencies and configurations bundled — “it runs the same everywhere”.

7. What is the role of requirements.txt in Python projects and Docker containers?
- It lists all Python libraries required for the project.
- Docker uses it to install dependencies automatically inside the container.

8. Why do we expose ports in Docker containers?
- Exposing ports (like 5000:5000) makes the container’s web app accessible to the host machine.

9. How would you scale your API to handle 1000 requests per second?
- Use a WSGI server (like Gunicorn or uWSGI)
- Add load balancing and horizontal scaling with multiple containers
- Use caching and asynchronous request handling
 
10. What are some security considerations when deploying ML models as APIs?

- Validate and sanitize input data
- Use HTTPS
- Limit request rate (rate limiting)
- Keep model and data files secure
- Avoid exposing model internals or sensitive info

### Author
Akanksha Singh
Software Engineer @NashTech

### 🌟 Thank You

This project is created as part of the PI-Shaped Learning Program
Session: MLOps – From Model to Production