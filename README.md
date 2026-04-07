# Air Quality Prediction using Satellite Images

This project provides a Streamlit application that predicts the Air Quality Index (AQI) using a combination of street-level captured images and satellite images (including 7-band multi-spectral data).

## Project Structure

- `app.py`: The main Streamlit web application.
- `utils/`: Contains utility functions to fetch satellite data and make AQI predictions.
- `models.py`: Contains modeling architecture or inference scripts.
- Notebooks (`eda.ipynb`, `satellite_images.ipynb`, `aqi-prediction.ipynb`): Jupyter notebooks used for Exploratory Data Analysis, working with satellite image APIs, and training prediction models.
- `requirements.txt`: Python package dependencies.
- `earth.py` / `earth_7bands.py`: Scripts likely used for fetching and processing Earth Engine/satellite data.

## Notebooks & Model Training

This repository includes several Jupyter Notebooks for data analysis and deep learning:

- **`aqi-prediction.ipynb`**: This is the core model training and experimentation notebook. It is designed to run in a GPU-accelerated environment (like Kaggle) and demonstrates building a **multi-modal PyTorch model** that:
  - Takes two separate image modalities as inputs (street-level images and 7-band satellite imagery).
  - Utilizes pre-trained base feature extractors such as `mobilenet_v3_small` or vision transformers.
  - Fuses the extracted features using selectable attention mechanisms (e.g., Sigmoid Gated, Softmax Gated, or Cross Attention).
  - Jointly predicts the primary AQI alongside distinct particulate and gas pollutants (PM2.5, PM10, O3, CO, SO2, NO2) via simultaneous regression heads.
  - Logs model configurations and learning metrics natively to **Weights & Biases (wandb)**.

## Prerequisites

Before setting up the project, make sure you have the following installed:
- [Python 3.8+](https://www.python.org/downloads/)
- [pip](https://pip.pypa.io/en/stable/installation/)
- Active internet connection (to fetch satellite images and maps dynamically).

## Installation

1. **Clone or Download the Repository:**
   If you have a git repository set up, clone it. Otherwise, open this project directory in your terminal.

2. **Create a Virtual Environment (Recommended):**
   ```bash
   python -m venv venv
   ```
   - **On Windows:**
     ```bash
     venv\Scripts\activate
     ```
   - **On macOS/Linux:**
     ```bash
     source venv/bin/activate
     ```

3. **Install Dependencies:**
   Install all the required Python packages for running the web app and notebooks:
   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

1. **Start the Streamlit App:**
   From the root folder of the project, run the following command:
   ```bash
   streamlit run app.py
   ```

2. **Open the App in your Browser:**
   Streamlit will automatically open a browser window for you at `http://localhost:8501`. If it doesn't, navigate to this URL manually.

## How to Use the App

1. **Upload or Capture Image:** In the sidebar, you can either upload an existing street-view image (JPG/PNG) or enable your web camera to take a picture.
2. **Retrieve Location:** Click the button in the sidebar to fetch your current GPS coordinates. Ensure you grant location permissions in your web browser.
3. **View Results:** Once you have provided an image and your location, the app will:
   - Display the captured image.
   - Fetch the corresponding overhead satellite image and the 7-band satellite image representations.
   - Run predictions using the built-in models and output real-time readings for **AQI, PM2.5, PM10, O3, CO, SO2, and NO2**.
   - Plot your location and AQI status on an interactive 3D map.

## Troubleshooting

- **Location Not Found:** Please ensure that your browser's location settings are turned on and you have granted access to the web page.
- **Missing Satellite Images:** Make sure you have a working internet connection, and the coordinate mapping logic (APIs used in `utils/fetch_satellite.py` or `earth.py`) does not require an active API key or, if it does, that it is correctly configured in your environment.
