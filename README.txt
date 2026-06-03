# Sign Language to Speech Conversion

A real-time American Sign Language (ASL) alphabet recognition system built using Computer Vision and Deep Learning. The system captures hand gestures through a webcam, classifies the corresponding ASL alphabet using a Convolutional Neural Network (CNN), and converts the prediction into speech output.

## Features

* Real-time hand gesture recognition using a webcam
* Recognition of ASL alphabets (A–Z)
* CNN-based image classification model
* Speech output using Google Text-to-Speech (gTTS)
* Pre-trained model included for immediate inference
* Training and inference workflows provided through Jupyter Notebooks

## Project Structure

```text
Sign-Language-to-Speech/
│
├── ASL_train.ipynb          # Model training notebook
├── ASL_Real-Time.ipynb      # Real-time prediction notebook
├── asl_classifier.h5        # Pre-trained model
├── requirements.txt
├── README.md
│
├── Output_Images/
│   └── realtime_prediction.png
│
└── Project_Report/
    └── SIGN LANGUAGE - TO - SPEECH.pdf
```

## Sample Output

Add your screenshot below:

```markdown
![Real-Time Prediction](Output_Images/realtime_prediction.png)
```

The system captures a hand gesture, preprocesses the image, predicts the corresponding ASL alphabet, and displays the result in real time.

## Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-Learn
* gTTS
* Playsound

## Installation

Clone the repository:

```bash
git clone <repository-link>
cd Sign-Language-to-Speech
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Running the Project

### Option 1: Use the Pre-trained Model

1. Open `ASL_Real-Time.ipynb`
2. Ensure `asl_classifier.h5` is present in the project directory
3. Run all notebook cells
4. Show an ASL hand gesture within the webcam region

### Option 2: Train the Model

1. Prepare the dataset in the required directory structure
2. Open `ASL_train.ipynb`
3. Run all notebook cells
4. The trained model will be saved as:

```text
asl_classifier.h5
```

5. Run `ASL_Real-Time.ipynb` using the newly trained model

## Future Improvements

* Recognition of complete words and sentences
* Improved UI for prediction display
* Support for dynamic gestures
* Confidence score visualization
* Expanded dataset and gesture vocabulary

## Acknowledgements

This project was developed as a student learning project in Computer Vision and Deep Learning.

The work was adapted and modified from the open-source project:

https://github.com/beingaryan/Sign-To-Speech-Conversion

## License

This project follows the license provided in the original repository.
