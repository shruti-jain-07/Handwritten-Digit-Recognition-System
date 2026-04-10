# content for README.txt

"""
# Handwritten Digit Recognition System
# Built with TensorFlow, Flask, and OpenCV

--- 
## PROJECT OVERVIEW
This project is a full-stack Machine Learning application. It allows users to draw a 
digit (0-9) on a web-based canvas and uses a Convolutional Neural Network (CNN) 
to predict the digit in real-time.

---
## FILE DESCRIPTIONS

1. app.py (The Backend)
   - Built using Flask.
   - Loads the trained model 'mnist_cnn.h5'.
   - Handles image preprocessing: Decodes base64 drawings, finds the digit 
     bounding box, resizes to 28x28, and normalizes pixel values.
   - Provides the '/predict' API endpoint.

2. train_model.py (The Brain)
   - Contains the CNN architecture logic using Keras/TensorFlow.
   - Layers include Conv2D (feature detection), MaxPooling (downsampling), 
     BatchNormalization (stability), and Dropout (overfitting prevention).
   - Trains on the MNIST dataset and saves the weights.

3. index.html (The Interface)
   - A modern, cyberpunk-themed frontend.
   - Uses HTML5 Canvas for drawing.
   - Uses JavaScript to send images to the backend and display confidence scores.

4. requirements.txt
   - Lists necessary libraries: flask, tensorflow-cpu, opencv-python-headless, numpy.

---
## INSTALLATION & USAGE

1. Install Dependencies:
   pip install -r requirements.txt

2. Run the Server:
   python app.py

3. Access the Web App:
   Open http://127.0.0.1:5000 in your browser.
---
"""