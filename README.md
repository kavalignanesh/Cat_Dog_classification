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

## ▶️ How to Run
1. Open the notebook in Google Colab
2. Run all cells
3. Upload an image for prediction

## ⚠️ Note
This model is trained only on cat and dog classes.  
The notebook labels middle-range model scores as “Unknown.” This is a simple confidence threshold, not a guarantee that other animal or object types will always be rejected.

## 📌 Future Improvements
- Multi-class classification
- Higher resolution images
- Deployment as web application (Streamlit)
