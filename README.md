# German Traffic Sign Recognition with CNN

This project is my capstone computer vision project. I trained a CNN model to classify German traffic sign images into 43 different classes.

I wanted this project to be more than a basic image classification notebook, because the dataset has many classes and the result can be connected to a real use case: recognizing traffic signs from uploaded images.

## Project Goal

The goal is to recognize the correct traffic sign class from an image.

This type of model can be useful for:

- driver assistance systems,
- traffic sign recognition demos,
- image classification practice,
- computer vision portfolio work.

## Dataset

Source: [GTSRB - German Traffic Sign Recognition Benchmark on Kaggle](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)

The dataset is not included in this repository because it should be downloaded directly from Kaggle.

## What I Worked On

- Loaded the traffic sign image folders.
- Checked the class structure.
- Created train and validation image generators.
- Built a CNN model with Keras.
- Trained the model on 43 traffic sign classes.
- Evaluated the validation accuracy and loss.

## Model

The model is a basic CNN using:

- `Conv2D`
- `MaxPooling2D`
- `Flatten`
- `Dense`
- `softmax` output layer

## Result

The model reached approximately:

| Metric | Result |
|---|---:|
| Validation Accuracy | 0.91 |
| Validation Loss | 0.31 |

## What I Learned

This project helped me understand the difference between binary image classification and multi-class image classification. Working with 43 classes made the project more realistic and showed me why folder structure, image size, and validation data are important in CNN projects.

## Files

- `german-traffic-sign-recognition-cnn.ipynb` - full notebook
- `README.md` - project summary
- `requirements.txt` - required libraries

## Tools

- Python
- TensorFlow / Keras
- Pandas
- Matplotlib

## Possible Improvements

- Add more epochs.
- Use data augmentation.
- Add a Streamlit or Gradio upload interface.
- Save and load the trained model for live prediction.
