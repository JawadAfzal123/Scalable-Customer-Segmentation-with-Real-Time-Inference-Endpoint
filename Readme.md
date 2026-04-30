## Overview

This project demonstrates the development of a **scalable machine learning model** for **customer segmentation** with real-time inference capabilities. The solution involves segmenting customers based on unstructured data to enable tailored marketing strategies, leveraging tools such as **FastAPI**, **Docker**, **Kubernetes**, and **GitHub Actions** for deployment, scalability, and continuous integration.

![kuber\_doc\_seg](https://github.com/Abhi0323/Real-Time-Customer-Segmentation-with-Scalable-Kubernetes-Deployment-and-CI-CD-Integration/assets/112967999/099442ac-08ae-4dc7-92cd-79c871e25e35)

For an in-depth blog post explaining the entire process, refer to this [link](https://medium.com/@abhishekgoud1212/building-a-scalable-ml-model-with-real-time-inference-endpoint-for-customer-segmentation-e511cbec5bb3).

---

## Business Problem

Customer segmentation is critical for businesses looking to tailor their marketing strategies and improve customer engagement. By clustering customers based on behavioral data, companies can create personalized experiences. This project addresses the challenge by building a machine learning model that segments customers and delivers real-time predictions via a REST API.

---

## Project Workflow

The workflow is organized into several interconnected steps:

1. **Data Ingestion:** Load and prepare the customer dataset.
2. **Data Transformation:** Clean and preprocess the data for model training.
3. **Model Training:** Apply **K-Means clustering** and determine the optimal number of clusters using the **Elbow Method**.
4. **Real-Time Inference:** Develop a REST API with **FastAPI** to serve the trained model for real-time predictions.
5. **Containerization:** Use **Docker** to ensure consistent deployment across different environments.
6. **Deployment:** Deploy the application on a **Kubernetes** cluster for scalability and high availability.
7. **CI/CD Pipeline:** Automate the build and deployment process with **GitHub Actions** for continuous integration and deployment.
8. **Testing:** Verify model performance with **Postman** and a **Gradio** interface on **Hugging Face Spaces** for user-friendly interaction.

---

## Project Structure

```
.
├── .github/workflows       # GitHub Actions workflows
│   └── deploy.yml
├── artifacts               # Directory for storing artifacts like models
├── src                     # Source code for the application
│   ├── components          # Data ingestion, transformation, and model training
│   ├── pipeline            # Prediction pipeline
│   ├── utils               # Utility functions
├── Dockerfile              # Docker configuration file
├── deployment.yaml         # Kubernetes deployment configuration
├── service.yaml            # Kubernetes service configuration
├── requirements.txt        # Python dependencies
├── main.py                 # FastAPI application
└── README.md               # Project description
```

---

## Key Technologies

* **FastAPI:** Framework for building the REST API that serves real-time predictions.

* **Docker:** Containerization tool that ensures consistent environments for development and deployment.

  ![Docker Screenshot](https://github.com/Abhi0323/Real-Time-Customer-Segmentation-with-Scalable-Kubernetes-Deployment-and-CI-CD-Integration/assets/112967999/11968d08-ad8d-46b9-b6ae-365677918b5d)

* **Kubernetes:** A container orchestration platform used for deploying, scaling, and managing the application.

  ![Kubernetes Screenshot](https://github.com/Abhi0323/Real-Time-Customer-Segmentation-with-Scalable-Kubernetes-Deployment-and-CI-CD-Integration/assets/112967999/3d91eda6-232d-4701-934c-91d2a90a10f8)

* **GitHub Actions:** Automates the CI/CD pipeline for seamless integration and deployment.

* **Azure:** Used for **Azure Container Registry** to store Docker images and **Azure Kubernetes Service** (AKS) for hosting the Kubernetes cluster.

---

## Testing

* **Postman:** Used to test the REST API endpoints and validate the response.

  ![Postman Screenshot](https://github.com/Abhi0323/Real-Time-Customer-Segmentation-with-Scalable-Kubernetes-Deployment-and-CI-CD-Integration/assets/112967999/21156ce5-46d6-4291-bf65-99d6fad0a314)

* **Gradio Interface:** A user-friendly interface hosted on **Hugging Face Spaces** for testing the model in real-time.

  ![Gradio Screenshot](https://github.com/Abhi0323/Real-Time-Customer-Segmentation-with-Scalable-Kubernetes-Deployment-and-CI-CD-Integration/assets/112967999/a733ff45-df63-4866-96f1-7367f1c24708)

---

## Conclusion

This project provides an end-to-end solution for scalable **customer segmentation**, enabling businesses to deliver personalized marketing strategies. By integrating real-time inference with modern tools like Docker, Kubernetes, and FastAPI, the solution is both scalable and easy to deploy, improving operational efficiency and customer engagement.

---
