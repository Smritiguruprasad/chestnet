# ChestNet

ChestNet is a chest X-ray classification project built during a hackathon. It uses deep learning to classify chest X-ray images into three categories: Normal, Pneumonia, and Tuberculosis.

The project uses a ResNet34 model with FastAI for image classification, Grad-CAM for visualisation, and Streamlit for the web interface.

## Classes

- Normal
- Pneumonia
- Tuberculosis

The dataset contains 450 images, with 150 images per class.

## Tech Stack

- Python
- PyTorch
- FastAI
- ResNet34
- Grad-CAM
- Streamlit
- Kaggle API
- Google Colab (T4 GPU)

## Workflow

1. Download and organise the chest X-ray dataset using the Kaggle API.
2. Preprocess the images for training.
3. Train a ResNet34 model using FastAI.
4. Use Grad-CAM to visualise the regions influencing predictions.
5. Build a Streamlit interface to test the model with chest X-ray images.

## Project Files

- `ChestNet.ipynb` – Notebook containing the dataset setup and model training.
- `app.py` – Streamlit application.

## Running the Project

Open `ChestNet.ipynb` in Google Colab and run the cells in order.

For the Streamlit application, install the required dependencies and run:

```bash
streamlit run app.py
```

## Note

This project was developed for educational and hackathon purposes. It is not intended to be used as a substitute for professional medical diagnosis.
