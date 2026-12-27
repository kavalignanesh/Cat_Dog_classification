# Cats and Dogs Classifier

This project is a CNN-based image classification system built using TensorFlow.

## 🚀 Features
- Image classification using Convolutional Neural Network (CNN)
- Data preprocessing and augmentation
- OpenCV-based image handling
- Real-time prediction on uploaded images
- Confidence-based classification (Cat / Dog / Unknown)

## 🛠️ Technologies Used
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib

## 📊 Model Details
- Dataset: CIFAR-10 (filtered for cats and dogs)
- CIFAR-10 source images are 32x32 and are resized to 96x96 for MobileNetV2
- Binary classification (Cat vs Dog)

## How to run in Google Colab

1. Open `Cat_Dog_classification.ipynb` in Google Colab.
2. Optionally select a GPU under **Runtime → Change runtime type** for faster training.
3. Run the cells in order. The notebook installs dependencies, downloads CIFAR-10 and trains the model.
4. When prompted, upload an image to run a prediction.

The notebook uses `google.colab.files` for uploads, so its upload cell requires Colab.

## ⚠️ Note
This model is trained only on cat and dog classes.  
The notebook labels middle-range model scores as “Unknown.” This is a simple confidence threshold, not a guarantee that other animal or object types will always be rejected.

## 📌 Future Improvements
- Multi-class classification
- Higher resolution images
- Deployment as web application (Streamlit)
