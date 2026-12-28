# AI-Based Road Damage Detection System

An AI-powered road damage detection system using YOLOv8 and Computer Vision. The application detects possible road damages from uploaded road images and displays bounding boxes with confidence scores.

## Features
- Upload road images.
- Detect road damage using YOLOv8.
- Display detected damage with bounding boxes.
- Show damage classes and confidence scores.
- Interactive web interface using Gradio.

## Technologies Used
- Python
- YOLOv8 (Ultralytics)
- OpenCV
- NumPy
- Pillow
- Gradio
- Google Colab

## Damage Classes
- D00 – Longitudinal Crack
- D10 – Transverse Crack
- D20 – Alligator Crack
- D40 – Pothole

## Dataset
The project uses the Road Damage Dataset (RDD 2022), with an India dataset subset.

Training images: 6,164  
Validation images: 1,542

## Model Training
- Model: YOLOv8n
- Epochs: 30
- Image Size: 640
- Overall Precision: 0.366
- Overall Recall: 0.290
- mAP@50: 0.287
- mAP@50-95: 0.123

Note: Detection performance varies across damage classes. D10 detection requires further improvement.

## Live Demo
[Try the AI-Based Road Damage Detection System](https://88fae33bee7be31c6.gradio.live)

Note: The Gradio demo link is temporary and may expire.

## Project Notebook
See `Road_Damage_Detection_project.ipynb` for the implementation and training workflow.

## Future Scope
- Improve model accuracy.
- Add more road damage categories.
- Train with a larger and more balanced dataset.
- Deploy the application on permanent hosting.

## Author
Tikam Patidar

GitHub: https://github.com/tikam-patidar
